# Architecture

> 知家后端是一个**单体部署**的 Spring Boot 应用,但业务代码按业务能力划分为 9 个独立模块,由 Spring Modulith 在编译期强制守护边界。决策详见 [ADR-011](../blob/main/docs/adr/011-modular-monolith-and-module-boundaries.md)。

## 模块依赖图

```
system                ◀── (无业务依赖;被多方引用)
  ▲
identity              ◀── 认证、用户、会话
  ▲
household             ◀── 家庭管理、初始化、邀请
  ▲   ▲
catalog ──────────► file  ◀── 文件存储、附件挂载
  ▲
location              ◀── 存储位置
  ▲
inventory ─────────────► file  (批次附件,见 ADR-019)
  ▲
reminder              ◀── 提醒规则、提醒任务、定时通知
  ▲
reporting             ◀── 只读查询端口、投影、CSV 导出
```

完整 `allowedDependencies` 列表见 [Module-Map](Module-Map) 或 `package-info.java` 注解。

---

## 公开契约三件套

跨模块**只能**交换这三类公开类型:

1. **Api 接口** — 模块根包 `<Module>Api` 是唯一公开入口
2. **DTO / record** — 数据载体,公开在 Api 旁
3. **公开领域事件** — record 类型跨模块事件,**字段只能追加,不可重排或删除**(消费者必须容忍新键缺失)

实体(Entity)、Mapper、XML 映射、持久化对象都在 `internal/persistence/`,**绝不能**作为跨模块类型。

---

## 模块边界怎么被守护

```java
// ModularityTests — CI 自动运行
ApplicationModules.of(ZijaApplication.class).verify()
```

- 跨模块 import `internal` 子包 → **编译失败**
- 出现循环依赖 → **编译失败**
- `allowedDependencies` 未声明 → **编译失败**

新增模块时:在 `package-info.java` 用 `@ApplicationModule(allowedDependencies = {...})` 声明;额外暴露子包用 `@NamedInterface("spi")`;依赖方写 `allowedDependencies = {"模块名::spi"}`。

---

## 持久化

| 主题 | 决策 |
|---|---|
| ORM | MyBatis-Plus 3.5.16(简单 CRUD 用 `BaseMapper` + Lambda Wrapper;复杂聚合用模块自有 XML) |
| 分页 | `PaginationInnerInterceptor(DbType.POSTGRE_SQL)`,**注册顺序必须最后** |
| 乐观锁 | `OptimisticLockerInnerInterceptor` 用于元数据实体(物品、位置、提醒规则) |
| 库存扣减 | **不用**乐观锁插件,改用显式 `SELECT ... FOR UPDATE`(自定义 XML) |
| 逻辑删除 | **不启用全局** `@TableLogic`;归档/停用/冲正全部用显式业务状态字段 |
| 主键 | UUID(`id-type: assign_uuid`);`map-underscore-to-camel-case` 启用 |
| 实体可见性 | **只在本模块内部**;跨模块靠 Api + DTO |

详细持久化设计见 [Database-and-Migrations](Database-and-Migrations)。

---

## 前后端连接

- 后端 `http://localhost:8080`(开发) → 生产由 nginx 反代 `/api`
- 前端 `http://localhost:5173`(Vite dev),代理 `/api` 到后端
- 所有 API 走 `/api/v1` 前缀,业务错误用 [RFC 7807 Problem Details](API-Conventions#错误格式)
- 每次请求分配 `X-Request-Id`(UUID,带 MDC),响应、错误体、日志中都能查到

---

## 安全模型

| 主题 | 实现 |
|---|---|
| 认证 | 服务端会话(`ZIJA_SESSION` Cookie,HttpOnly + SameSite=Lax;Secure 跟随传输层) |
| CSRF | `GET /api/v1/auth/csrf` 拿 token,前端 `X-XSRF-TOKEN` 头带回 |
| 公开端点 | login、CSRF、家庭 bootstrap/status、邀请 inspect/redeem、owner 恢复、Swagger UI、actuator health、系统 info |
| 其它 | 必须登录 |
| 备份 / 恢复 | **不走应用内部**,宿主机脚本驱动,产物是自包含目录 |

---

## 测试栈

| 层 | 工具 |
|---|---|
| 单元测试 | `@SpringBootTest` + `@MockitoBean` 模拟模块 API |
| 集成测试 | **一个 JVM 范围的 Postgres 容器**(`SharedPostgres.get()` + `@DynamicPropertySource`),禁止 `@Testcontainers`/`@ServiceConnection` |
| 类间隔离 | `TestDb.cleanAll(jdbcTemplate)` 走**固定顺序** TRUNCATE;新表必须登记 `TestDb.TABLES`,否则 `TestDbTableCoverageTest` 失败 |
| Controller | `@AutoConfigureMockMvc`,共享基类 `AbstractMockMvcIntegrationTest` / `AbstractWebMvcSliceTest` |
| 守护测试 | `ModularityTests`、`DependencyAlignmentTests`、`NoBackgroundSchedulingInTestsTest`、`TestDbTableCoverageTest`、`OpenApiContractTest`、`DocumentationTests` |
| 前端 | Vitest + jsdom + `@vue/test-utils` + Element Plus 全局插件 + `vi.mock()` mock API |
| E2E | Playwright,需要完整运行栈 |

---

## Gotchas(踩过才知道)

1. **测试里所有后台调度都必须关**。`application.properties` 把每个 `zija.schedule.*` cron 设成 `-`。后台写入会和 TRUNCATE 抢,在 CI 偶发死锁。直接调用 `scanAt` / `sendDailyDigests` / `retryOnceNow` 来覆盖调度器。`NoBackgroundSchedulingInTestsTest` 守护。
2. **调度器时区固定**为 `Asia/Shanghai`(`zija.schedule.zone`)。新加定时任务和任何按日期切的逻辑必须用同一个 `Clock`,别用 JVM 默认时区 —— 否则扫描日会漂一天。
3. **Element Plus 主题按需引入**只扫描 `<template>`。`ElMessageBox.confirm` / `ElMessage.error` 等 JS API 不触发 CSS 自动导入,需要在 `main.ts` 显式 import 对应 CSS(`el-message-box.css`、`el-overlay.css`、`el-message.css`),否则运行时定位/可见性会炸,**构建不报错**。

完整约定见 [Development](Development) 与 `CLAUDE.md`。