# 知家（zija） Wiki

> 面向单个家庭、多位成员的私有化物品与库存管理系统。记录耐用品与消耗品的批次、位置与库存数量,所有变更以**不可变流水**作为事实来源,支持盘点、过期提醒、报表与 CSV 导出、文件完整性检查、备份与恢复。

**仓库**:<https://github.com/KeroroC/zija>
**默认分支**: `dev` 开发,`main` 触发部署
**许可证**: MIT

---

## 这本 Wiki 适合谁

| 你想…… | 看这里 |
|---|---|
| 了解整体架构与模块边界 | [Architecture](Architecture) → [Module-Map](Module-Map) |
| 写新功能、加测试、本地跑起来 | [Development](Development) |
| 调整数据库或迁移 | [Database-and-Migrations](Database-and-Migrations) |
| 改前端、做样式、做交互 | [Frontend-and-Design-System](Frontend-and-Design-System) → [Visual-Design](Visual-Design) |
| 调 API、加端点、查错误格式 | [API-Conventions](API-Conventions) |
| 部署到家庭服务器或 NAS | [Deployment-and-Ops](Deployment-and-Ops) |
| 让 agent 在这个仓库工作 | [Agent-Workflow](Agent-Workflow) |

仓库根目录还有几份长文与本 wiki 等位:

- `README.md` — 部署三选一 + 首次使用 + 验证
- `CONTEXT.md` — **唯一领域术语表**(物品/批次/流水/挂载点/知识来源……)
- `CLAUDE.md` — 项目工作约定(命令、测试模式、gotcha)
- `docs/adr/` — 25 份架构决策记录(模块边界、并发、备份、AI 边界……)
- `docs/deploy/` — 部署、CloudBase、备份恢复、故障排除、发行说明
- `docs/design/` — 系统设计、视觉规范、AI 能力规范

---

## 一句话架构

> **模块化单体**(Spring Modulith 9 模块)+ **Vue 3 + Element Plus** 前端 + **PostgreSQL 17 + pgvector**,不可变流水为事实来源,所有跨模块契约由 `ModularityTests` 在编译期守护。

---

## 核心领域(摘自 `CONTEXT.md`)

- **物品 / 批次 / 库存位 / 流水** — 库存域四件套;**流水是事实来源**(`入库 / 领用 / 报损 / 盘点调整 / 移位 / 冲正`),其它都是投影。
- **附件 / 挂载点 / 回收站 / 永久删除 / 封面** — 文件域;附件任一时刻恰好挂在家庭、物品或批次之一。
- **查询端口 / 投影 / 导出 / 全局搜索** — 报表域四件套;投影允许短时间最终一致。
- **家庭事实 / 知识来源 / 知识准备状态 / 家庭问答 / 回答依据** — AI 域;只读、可追溯、可禁用。
- **提醒任务 / 任务状态 / 任务快照** — 提醒域;任务由 reconcile 过程按当前规则与库存建立。
- **备份 / 备份批次标识 / 恢复 / 应用版本** — 发布加固;备份与恢复与数据库处于同一备份策略。

完整定义与"避免用词"见 [CONTEXT.md](../blob/main/CONTEXT.md)。