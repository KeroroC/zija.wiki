# Agent Workflow

> 给在这个仓库工作的 agent(人或 AI)看的工作约定。仓库根 `CLAUDE.md` 是概要,这里是完整版。

## 文档地图

> 进来先读这四份,再动手。

| 文件 | 内容 | 时机 |
|---|---|---|
| `README.md` | 三种部署方式 + 首次使用 + 验证 | 第一次接触项目 |
| `CONTEXT.md` | **唯一**领域术语表(物品/批次/流水/挂载点/知识来源……) | 命名任何概念前 |
| `CLAUDE.md` | 命令、测试模式、模块边界、gotcha | 改代码前 |
| `docs/adr/` | 25 份架构决策记录 | 进入特定领域前 |

各领域深读:

| 想做的 | ADRs |
|---|---|
| 改模块边界 | 011 |
| 改库存并发 / 幂等 | 014 |
| 改附件 | 019 |
| 改提醒任务 | 016 |
| 改报表 / 投影 / 导出 | 004 / 005 / 017 |
| 改备份恢复 | 009 |
| 改 AI 边界 | 020 / 021 / 022 / 023 / 024 / 025 |
| 改审计 | 006 |

---

## 领域词汇

> **用 `CONTEXT.md` 的术语,不要用同义词。** "商品"不是物品、"记录"不是流水、"文件"不是附件(业务文档意义下)。

输出里命名任何领域概念(issue 标题、refactor 提案、测试名)时,用 `CONTEXT.md` 里定义的词。

找不到的术语 → 你要么在造项目不用的语言(重新想),要么真有空白(记录下来给 `/domain-modeling`)。

---

## ADR 冲突

输出如果和已有 ADR 矛盾,**显式指出**,别静默覆盖:

> _与 ADR-011(模块化单体)冲突,但值得重开因为……_

---

## Issue tracker:GitHub

完整约定见 [`docs/agents/issue-tracker.md`](../blob/main/docs/agents/issue-tracker.md)。

```bash
# 创建
gh issue create --title "..." --body "..."

# 读取(含评论 + 标签)
gh issue view <number> --comments

# 列表(过滤 open + 标签)
gh issue list --state open --json number,title,body,labels,comments \
  --jq '[.[] | {number, title, body, labels: [.labels[].name], comments: [.comments[].body]}]'

# 评论
gh issue comment <number> --body "..."

# 标签
gh issue edit <number> --add-label "..." / --remove-label "..."

# 关闭
gh issue close <number> --comment "..."
```

`gh` 在 clone 内自动从 `git remote -v` 推仓库。

### 阻塞(用 GitHub 原生 issue dependencies)

```bash
# 加边
gh api --method POST repos/<owner>/<repo>/issues/<child>/dependencies/blocked_by \
  -F issue_id=<blocker-db-id>

# blocker 的 db id(注意是 database id,不是 number / node_id)
gh api repos/<owner>/<repo>/issues/<n> --jq .id

# 活闸门:issue_dependencies_summary.blocked_by > 0 就是被阻塞
```

未启用 dependencies → 在子任务顶部加 `Blocked by: #<n>, #<n>`。

---

## Triage 标签

完整映射见 [`docs/agents/triage-labels.md`](../blob/main/docs/agents/triage-labels.md)。

| 角色 | 标签 | 含义 |
|---|---|---|
| `needs-triage` | `needs-triage` | 维护者需评估 |
| `needs-info` | `needs-info` | 等报告人补充 |
| `ready-for-agent` | `ready-for-agent` | 完全明确,可交给 AFK agent |
| `ready-for-human` | `ready-for-human` | 需要人来实现 |
| `wontfix` | `wontfix` | 不处理 |

skill 说"应用 AFK-ready triage 标签"时,用 `ready-for-agent`。

---

## 改代码前自检清单

- [ ] 读了 `CONTEXT.md` 里相关术语
- [ ] 读了相关 ADR(模块边界 / 并发 / 备份 / AI 边界 ……)
- [ ] 知道要改的模块在依赖图里的位置
- [ ] 不跨模块 import `internal`
- [ ] 不引入第二种强调色(色板看 [Visual-Design](Visual-Design))
- [ ] 不改历史迁移文件,只写新的向前迁移
- [ ] 不在测试里启用后台 cron
- [ ] 新增 Element Plus JS API 时检查 `main.ts` 显式 import CSS
- [ ] 新增表登记到 `TestDb.TABLES`
- [ ] Commit 信息中文主体 + 英文前缀(`fix:` / `feat:` / `refactor:` / `test:` / `docs:` / `chore:`)

---

## 提 PR / 合 main 的流程

1. `dev` 分支开发
2. CI 在 `dev` 上跑 `mvnw verify` + 前端 test/build
3. 合到 `main` 触发部署烟囱 + Playwright
4. 紧急修复 → 单独 hotfix 分支直接合 `main`,事后回填 `dev`

---

## 报告发现

- 看到的代码 bug / 不一致 / 文档错误 → 开 issue 走 triage
- "完成了 X" → 在 commit message 里说,**不要**含糊
- 跳过的步骤 → **说**跳过了什么、为什么(避免假装做了)
- 测试失败 → **报告失败**贴原始输出,别只说"通过"