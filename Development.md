# Development

> 本地开发、跑测试、加新功能、改模块边界 —— 一次性把所有命令和约定说清楚。基础约定见仓库根 `CLAUDE.md`。

## 环境要求

- JDK 25(Spring Boot 4.1.x + Spring Modulith 2.0.5)
- Node.js 24 + npm
- Docker Engine(含 Compose v2)
- Playwright Chromium(`npm --prefix frontend exec -- playwright install chromium`)

## 一次性准备

```bash
cp .env.example .env                       # 按需改密码
npm --prefix frontend install
npm --prefix frontend exec -- playwright install chromium
```

## 三个终端

```bash
make dev-db          # Postgres 17 容器(临时卷,停即丢)
make dev-backend     # Spring Boot, http://localhost:8080
make dev-frontend    # Vite dev server, http://localhost:5173(/api 代理到 8080)
```

## 常用命令

```bash
# 测试
make backend-test                       # cd backend && ./mvnw -q test
make frontend-test                      # npm --prefix frontend test
cd backend && ./mvnw test -Dtest=ClassName
cd backend && ./mvnw test -Dtest=ClassName#method
npm --prefix frontend test -- --reporter=verbose
npm --prefix frontend test -- ItemsPage
npm --prefix frontend run typecheck     # vue-tsc,build 之前会先跑
npm --prefix frontend run test:e2e      # Playwright,需要运行栈

# 构建
make backend-build                      # mvn package
make frontend-build                     # 包含 typecheck
make verify                             # 布局 + 所有测试 + 生产构建 + git diff --check

# 烟囱测试(创建临时卷,自动清理)
make compose-smoke                      # Compose 全栈健康检查
make e2e-smoke                          # Playwright 浏览器烟囱测试

# 布局 / 数据
make verify-layout                      # 只跑模块边界
make backup-test                        # 快照当前栈到 ./backups/
make restore-smoke                      # 在临时栈上验证最近备份

# 清理
make clean

# 运维
make recover-owner                      # 生成 owner 恢复链接(在容器里跑)
```

---

## 模块化 Monolith 实战

**新增跨模块端点**

1. 在被调模块的 `<Module>Api` 接口加方法签名
2. DTO 用 record,放在模块根包
3. 调用方依赖 `allowedDependencies` 里已经声明了被调模块
4. 跑 `./mvnw test -Dtest=ModularityTests`(CI 也会跑)

**新增模块**

见 [Module-Map](Module-Map#新增模块的标准动作)。

**禁止做的事**

- ❌ 跨模块 import 任何 `internal` 包 —— `ModularityTests` 会编译失败
- ❌ 跨模块 JOIN 他模块表 —— 复杂 SQL 写在模块自有 Mapper XML,`reporting` 的复杂报表只走自有投影表
- ❌ 跨模块传实体 —— 只能传 Api + DTO + 公开事件
- ❌ 启用 `@TableLogic` —— 归档/停用一律用业务状态字段
- ❌ 跨模块改领域事件字段 —— **只能追加,不能重排或删除**(消费者容忍新键缺失,反过来不成立)

---

## 测试约定

### 后端

| 场景 | 做法 |
|---|---|
| 单元 | `@SpringBootTest` + `@MockitoBean` mock 模块 Api |
| 集成 | **共享一个 JVM 范围 Postgres 容器**,通过 `SharedPostgres.get()` + `@DynamicPropertySource` 接入 |
| 类间隔离 | 测试类 setup 调 `TestDb.cleanAll(jdbcTemplate)`,走固定顺序 TRUNCATE |
| 新表 | 必须登记到 `TestDb.TABLES`,否则 `TestDbTableCoverageTest` 失败 |
| Controller | `@AutoConfigureMockMvc`,继承 `AbstractMockMvcIntegrationTest` / `AbstractWebMvcSliceTest` |
| 守护测试 | `ModularityTests`、`DependencyAlignmentTests`、`NoBackgroundSchedulingInTestsTest`、`TestDbTableCoverageTest`、`OpenApiContractTest`、`DocumentationTests` |
| 调调度器 | 直接调 `scanAt()` / `sendDailyDigests()` / `retryOnceNow()`,别依赖 `@Scheduled` 触发 |

> ⚠️ 集成测试里所有 `zija.schedule.*` cron 都设为 `-`,**禁止**让后台调度在测试里跑 —— 后台写会和 TRUNCATE 抢,CI 偶发死锁。

### 前端

- Vitest + jsdom 环境
- `@vue/test-utils` mount + Element Plus 全局插件
- API 模块用 `vi.mock()` 在模块级别 mock
- 组件测试不引入真实 HTTP

### E2E

- Playwright,需要运行栈(`make compose-smoke` 起)
- 跑 `npm --prefix frontend run test:e2e` 直接执行

---

## 提交与分支

- 默认分支:`dev`(开发)
- 发布:dev 合到 `main` 触发部署烟囱 + Playwright
- Commit 信息:**中文主体**,英文技术前缀(`fix:`、`feat:`、`chore:`、`docs:`、`refactor:`、`test:`)
- 4 空格 Java、2 空格 TS/Vue,LF + UTF-8 + final newline + trim trailing whitespace(`.editorconfig` 强制)
- Java `@Configuration` 一律 `@Configuration(proxyBeanMethods = false)`

---

## 调试技巧

| 问题 | 起点 |
|---|---|
| 某接口 500 | 先看响应里 `requestId`,再 `grep <requestId>` MDC 日志 |
| 模块边界报错 | `./mvnw test -Dtest=ModularityTests` 看具体依赖图 |
| 库存扣减并发问题 | 检查对应方法是否走 `SELECT ... FOR UPDATE`,没走就修 Mapper XML |
| CI 偶发死锁 | 99% 是测试里漏关了某个 `zija.schedule.*`,看 `NoBackgroundSchedulingInTestsTest` 报告 |
| Element Plus 组件不显示但没报错 | 检查 `main.ts` 是否显式 import 了对应 CSS(组件只走 JS API 时) |