# Frontend and Design System

> Vue 3 + TypeScript + Vite 7 + Vue Router 4 + Pinia 3 + Element Plus 2.10,Vitest 单测 + Playwright E2E。设计语言:**松间账册**(高端、精致、宁静)。完整视觉规范见 [Visual-Design](Visual-Design),上游文档 [`docs/design/redesign-visual-spec.md`](../blob/main/docs/design/redesign-visual-spec.md)。

## 项目布局

```
frontend/src/
  api/          # http.ts(getJson<T>() 统一错误处理 + X-Request-Id) + 各域 API 模块
  components/   # 共享组件(主要是 AppShell.vue)
  views/        # 页面级组件
    inventory/  # stock、lot、movement、stocktake
    reports/    # 报表读模型 + CSV 导出
    # 其它顶层:HomeView、LoginPage、BootstrapPage、ItemsPage、InventoryPage、
    #          LocationsPage、CatalogSettingsPage、MembersPage、InvitationRedeemPage、
    #          NotificationsView、RemindersView、ReminderRulesSettingsView、
    #          SystemStatusView、AuditLogPage、OwnerRecoveryPage、ProfilePage、NotFoundPage
  stores/       # Pinia(只有 session.ts —— 会话/UI 状态)
  router/       # Vue Router
  types/        # API 响应 TypeScript interface
  utils/        # date.ts、movement.ts
  styles/       # tokens.css(令牌 + Element --el-* 覆盖) + index.css(骨架/组件)
  test/         # 测试 setup
```

## 关键约定

| 主题 | 做法 |
|---|---|
| HTTP | 走 `getJson<T>()`,统一处理 RFC 7807 错误 + `X-Request-Id` 透传 |
| 代理 | Vite dev 把 `/api` 代理到 `http://localhost:8080` |
| Pinia | **只放**会话/UI 状态;**不缓存**服务端数据(短生命周期即可) |
| 测试 mock | API 模块用 `vi.mock()` 在模块级别 mock |
| 单测 | `@vue/test-utils` mount + Element Plus 全局插件 |
| API 类型 | 各 `types/*.ts` 里维护响应 interface,API 模块不内联 |

## Element Plus 按需引入(Gotcha ⚠️)

```ts
// vite.config.ts
Components({ resolvers: [ElementPlusResolver({ importStyle: "css" })] })
```

- `ElementPlusResolver` 只扫描 `<template>`,**JS API 不触发**
- `ElMessageBox.confirm`、`ElMessage.error`、`ElNotification` 等纯 JS 用法 → 必须在 `main.ts` 显式 import CSS:

```ts
// main.ts
import 'element-plus/theme-chalk/el-message-box.css'
import 'element-plus/theme-chalk/el-overlay.css'
import 'element-plus/theme-chalk/el-message.css'
// 缺哪个加哪个,缺的时候运行时定位/可见性炸,**构建不报错**
```

## 设计令牌

所有颜色/间距/圆角/阴影/字体走 `src/styles/tokens.css` 里的 CSS 变量(`--zj-*`)。

| 令牌 | 值 | 用途 |
|---|---|---|
| `--zj-canvas` | `#F6F5F1` | 主区背景(暖纸白) |
| `--zj-surface` | `#FFFFFF` | 卡片、表格、顶栏 |
| `--zj-surface-sunken` | `#EFEDE6` | 凹陷区、筛选条底 |
| `--zj-ink-900` | `#1F2721` | 主文字(带绿墨感,**非纯黑**) |
| `--zj-ink-600` | `#5A655D` | 次级文字 |
| `--zj-ink-400` | `#98A29A` | 占位、辅助 |
| `--zj-line` | `#E5E3DB` | 发丝边框 |
| `--zj-pine-800` | `#1C3A2F` | 侧边栏底、登录页底 |
| `--zj-pine-600` | `#2E5D4B` | 主按钮/主色 |
| `--zj-pine-50` | `#EFF4F0` | 行 hover 底 |
| `--zj-warning` | `#9C7426` | 低饱和赭金(仅警告) |
| `--zj-danger` | `#A3492F` | 低饱和砖红(仅删除/失败) |

**唯一强调色**是松绿(`--zj-pine-*`),**禁止**在组件里硬编码色值。

Element Plus 主题通过覆盖 `--el-*` 变量实现,不修改组件源码。

## 字体栈

通过 `@fontsource-variable` 自托管打包,**不走 CDN**(私有部署):

| 角色 | 字体栈 | 用途 |
|---|---|---|
| 展示/标题 | `"Noto Serif SC Variable", serif` | 品牌字标、h1/h2、页标题 |
| 界面正文 | `"Inter Variable", "PingFang SC", system-ui, sans-serif` | 组件、表格、表单 |
| 数字/代码 | `"JetBrains Mono", ui-monospace, monospace` | 邀请链接、安装 ID、IP、表格数字列 |

- 标题用衬线体(书卷气)
- 表格数字列 `font-variant-numeric: tabular-nums`

## 布局与栅格

- **4px 网格**:`4 / 8 / 12 / 16 / 24 / 32 / 48 / 64`
- 主区 `padding: 32px 40px`
- 页面容器 `.page-container`(`max-width: 1120px`)
- 窄表单页 `.page-container-narrow`(`max-width: 440px`)
- 页头 `.page-header`(flex 两端对齐)+ 衬线 `.page-title`(22px)+ `.page-subtitle`(13px),下距 24px
- 卡片内边距 24px;表格行高 ≥ 52px

## 圆角与阴影

| 令牌 | 值 | 用途 |
|---|---|---|
| `--zj-radius-sm` | 6px | 输入框、按钮、标签 |
| `--zj-radius-md` | 10px | 卡片、表格容器 |
| `--zj-radius-lg` | 14px | 抽屉、弹窗、登录卡 |

- **容器圆角 > 内部元素圆角**
- 优先底色分层,边框仅 `--zj-line` 发丝级
- 阴影带松绿/墨色调,禁止纯黑

## 动效

- 缓动:`--zj-ease-out: cubic-bezier(0.22, 1, 0.36, 1)`
- 时长:`--zj-dur-fast: 150ms`(hover/焦点),`--zj-dur-med: 240ms`(抽屉/弹窗)
- 按钮按下 `transform: scale(0.98)`
- 全局尊重 `prefers-reduced-motion`(关闭非必要动效)

## 关键 UI 模式

| 模式 | 类/位置 |
|---|---|
| 深色登录/入口页 | `.auth-stage` 全屏 `--zj-pine-800` 底 + 噪点 + 径向提亮 + 居中 `.auth-card` |
| 侧边栏 | `--zj-pine-800` 底;激活项 = 4px 左指示条 + `--zj-pine-100` 文字 + 8% 白底;两组(物品/家庭)+ `.nav-group-label` |
| 顶栏 | 56px 高;左侧家庭名;右侧 `.zj-badge` 描边药丸 + 登出文字按钮 |
| 全局噪点 | `body::after` 固定 SVG noise,3% 透明度,`pointer-events: none` |
| 可点击表格行 | `.table-clickable` → `cursor: pointer` + hover `--zj-pine-50` |
| 徽章 | `.zj-badge`(描边药丸)+ `.zj-badge-pine` / `.zj-badge-ink` / `.zj-badge-plain` |
| 状态点 | `.zj-dot`(7px)+ `.zj-dot-pine` / `.zj-dot-warn` / `.zj-dot-danger` / `.zj-dot-off` |

## 测试

```bash
npm --prefix frontend test                              # 全部
npm --prefix frontend test -- --reporter=verbose       # verbose
npm --prefix frontend test -- ItemsPage                # 单文件
npm --prefix frontend run typecheck                    # vue-tsc,build 前必跑
npm --prefix frontend run build                        # 包含 typecheck
npm --prefix frontend run test:e2e                     # Playwright(需运行栈)
```

## Gotcha ⚠️ 再提醒一次

JS API 用 Element Plus 组件时,**构建不报错,运行炸**。新加 `ElMessageBox.*` / `ElMessage.*` / `ElNotification.*` / `ElMessage.success` 等纯 JS 调用时,先去 `main.ts` 检查 CSS 是否已 import,没就加。