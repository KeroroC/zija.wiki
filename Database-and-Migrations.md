# Database and Migrations

> PostgreSQL 17 + pgvector,MyBatis-Plus 3.5.16,Flyway 自动迁移,UUID 主键,无全局逻辑删除。

## 连接与配置

- 驱动:PostgreSQL 17,**带 pgvector 扩展**(AI 模块向量化检索需要)
- 连接串:`ZIJA_DB_URL` / `ZIJA_DB_USERNAME` / `ZIJA_DB_PASSWORD`(Compose 默认 `postgres:5432`)
- 连接池:HikariCP(Spring Boot 默认)
- 启动时 Flyway 自动跑迁移

## 迁移(Flyway)

```
backend/src/main/resources/db/migration/
  V<version>__<description>.sql
```

- 启动时自动应用
- **forward-only**,新数据库幂等安全即可
- 命名:`V6__add_reminder_task_snapshot.sql`、`V7__ai_knowledge_source.sql`
- 不要手工改已应用的迁移文件 —— 写新的向前迁移

## 实体约定

| 主题 | 决策 |
|---|---|
| 主键 | UUID,`id-type: assign_uuid` |
| 字段映射 | `map-underscore-to-camel-case: true` |
| 审计字段 | `created_at` / `created_by` / `updated_at` / `updated_by`(操作者由 `StockChangedEvent` 等事件携带,见 ADR-006) |
| 软删除 | **不用** `@TableLogic`;归档/停用/冲正全部业务状态字段 |
| 表归属 | **严格属于模块**;跨模块 JOIN 禁止 |

## 复杂 SQL 怎么放

- 简单 CRUD:`BaseMapper<T>` + Lambda Wrapper
- 复杂聚合(库存一致性检查、报表、CSV 导出):**模块自有 Mapper XML**,放在 `src/main/resources/mapper/`
- 报表的复杂 SQL 只作用在 `reporting` 模块**自有投影表**上,不能直连 `inventory` / `catalog` 的事务表

## 库存扣减的正确姿势(ADR-014)

```xml
<!-- inventory/persistence/StockPositionMapper.xml -->
<update id="deductForUpdate">
  UPDATE stock_position
  SET quantity = quantity - #{delta}, updated_at = now()
  WHERE lot_id = #{lotId} AND location_id = #{locationId} AND quantity >= #{delta}
  <!-- 行锁由 SELECT ... FOR UPDATE 在前置查询里拿 -->
</update>
```

- **不用** `OptimisticLockerInnerInterceptor` 处理库存位(并发场景会假冲突)
- 走显式 `SELECT ... FOR UPDATE` 拿行锁,再 UPDATE
- 出库/报损/移位都走同一路径
- 幂等键由调用方传,重复请求返回同一结果

## 一致性检查

```
GET /api/v1/inventory/consistency-report
```

验证:**当前库存位数量 = Σ(入库 - 领用 - 报损 ± 盘点调整 - 移位)**,返回 discrepancies 数组。

- 备份恢复(`make restore-smoke`)会调这个端点验证
- `make verify` 的守护测试之一

## 投影表(Reporting,ADR-004)

- `reporting` 模块订阅他模块的公开领域事件
- 事务**提交后**写入自有扁平读模型表
- 允许短时间最终一致(投影落后事务几秒是正常的)
- 报表查询只走投影表,不走事务表
- 投影重建(`projection-rebuild`)需要源模块暴露"快照端口"(ADR-005),从源数据重新填充

## 关键 ADRs(数据相关)

| ADR | 标题 |
|---|---|
| [ADR-009](../blob/main/docs/adr/009-backup-restore-architecture.md) | 备份恢复架构 |
| [ADR-011](../blob/main/docs/adr/011-modular-monolith-and-module-boundaries.md) | 模块化单体与模块边界 |
| [ADR-013](../blob/main/docs/adr/013-inventory-data-model-and-immutable-movements.md) | 库存数据模型与不可变流水 |
| [ADR-014](../blob/main/docs/adr/014-inventory-concurrency-and-idempotency.md) | 库存并发与幂等性 |
| [ADR-015](../blob/main/docs/adr/015-dictionary-archive-and-location-reference.md) | 字典归档与位置引用 |
| [ADR-019](../blob/main/docs/adr/019-attachments-in-file-module.md) | file 模块的附件设计 |
| [ADR-024](../blob/main/docs/adr/024-ai-derived-data-rebuild-and-backup.md) | AI 派生数据的重建与备份 |
| [ADR-025](../blob/main/docs/adr/025-spring-ai-and-pgvector-for-ai-capability.md) | Spring AI + pgvector |

## 测试时的数据库

- 集成测试用**一个 JVM 范围** Postgres 容器(通过 `SharedPostgres.get()` + `@DynamicPropertySource`)
- **禁止**自己起 `@Testcontainers` 或 `@ServiceConnection` —— 测试基础设施已经被全局托管
- 测试间隔离靠 `TestDb.cleanAll(jdbcTemplate)` 走固定顺序 TRUNCATE
- 新增表 → 在 `TestDb.TABLES` 里登记,否则 `TestDbTableCoverageTest` 失败

## pgvector

- `CREATE EXTENSION IF NOT EXISTS vector;` 在迁移文件里启用
- AI 模块向量化检索用,见 ADR-025