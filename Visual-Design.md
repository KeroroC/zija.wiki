# Visual Design — 松间账册 / Pine Ledger

> **气质**:高端、精致、宁静 —— 一本装帧克制的家庭账册,不是鲜艳的 SaaS 后台。暖白纸面底、极低饱和度、大量留白、单一深松绿强调色。完整审计报告与实施优先级见 [`docs/design/redesign-visual-spec.md`](../blob/main/docs/design/redesign-visual-spec.md)。

## 三大原则

1. **唯一强调色**:松绿(`--zj-pine-*`)。**禁止**在组件里硬编码色值,**禁止**引入第二种强调色。
2. **暖灰墨色**:所有灰色统一偏暖绿一族,带绿墨感,**禁止**纯黑。
3. **底层令牌**:所有颜色/间距/圆角/阴影/字体走 `tokens.css` 里的 CSS 变量,Element Plus 通过覆盖 `--el-*` 变量实现,**不修改组件源码**。

## 色彩

| 令牌 | 色值 | 用途 |
|---|---|---|
| `--zj-canvas` | `#F6F5F1` | 主区背景(暖纸白) |
| `--zj-surface` | `#FFFFFF` | 卡片、表格、顶栏 |
| `--zj-surface-sunken` | `#EFEDE6` | 凹陷区、筛选条底、禁用态 |
| `--zj-ink-900` | `#1F2721` | 主文字(带绿墨感) |
| `--zj-ink-600` | `#5A655D` | 次级文字 |
| `--zj-ink-400` | `#98A29A` | 占位、辅助 |
| `--zj-line` | `#E5E3DB` | 发丝边框 |
| `--zj-pine-800` | `#1C3A2F` | 侧边栏底、登录页底 |
| `--zj-pine-600` | `#2E5D4B` | 主按钮/主色 |
| `--zj-pine-50` | `#EFF4F0` | 行 hover 底 |
| `--zj-warning` | `#9C7426` | 低饱和赭金(仅警告) |
| `--zj-danger` | `#A3492F` | 低饱和砖红(仅删除/失败) |

阴影带松绿/墨色调,**禁止**纯黑。

## 字体

通过 `@fontsource-variable` 自托管打包(私有部署,**不走 CDN**):

| 角色 | 字体栈 | 用途 |
|---|---|---|
| 展示/标题 | `"Noto Serif SC Variable", serif` | 品牌字标、h1/h2、页标题 |
| 界面正文 | `"Inter Variable", "PingFang SC", system-ui, sans-serif` | 组件、表格、表单 |
| 数字/代码 | `"JetBrains Mono", ui-monospace, monospace` | 邀请链接、安装 ID、IP、表格数字列 |

- 标题用衬线体(书卷气)
- 表格数字列 `font-variant-numeric: tabular-nums`

## 间距(4px 网格)

```
4 / 8 / 12 / 16 / 24 / 32 / 48 / 64
```

## 圆角

| 令牌 | 值 | 用途 |
|---|---|---|
| `--zj-radius-sm` | 6px | 输入框、按钮、标签 |
| `--zj-radius-md` | 10px | 卡片、表格容器 |
| `--zj-radius-lg` | 14px | 抽屉、弹窗、登录卡 |

- 容器圆角 > 内部元素圆角
- 优先底色分层,边框仅 `--zj-line` 发丝级

## 阴影

带松绿/墨色调,不写纯黑:`box-shadow: 0 8px 32px rgba(31, 39, 33, 0.08)`(不是 `rgba(0, 0, 0, 0.x)`)。

## 动效

| 令牌 | 值 |
|---|---|
| `--zj-ease-out` | `cubic-bezier(0.22, 1, 0.36, 1)` |
| `--zj-dur-fast` | 150ms(hover、焦点) |
| `--zj-dur-med` | 240ms(抽屉、弹窗) |

按钮按下 `transform: scale(0.98)`。

全局尊重 `prefers-reduced-motion`(关闭非必要动效)。

## 布局规范

- 主区 `padding: 32px 40px`
- `.page-container` `max-width: 1120px`(常规页)
- `.page-container-narrow` `max-width: 440px`(窄表单页)
- 页头 `.page-header`(flex 两端对齐)+ 衬线 `.page-title`(22px)+ `.page-subtitle`(13px),下距 24px
- 卡片内边距 24px
- 表格行高 ≥ 52px

## 关键 UI 模式

### 深色登录/入口页

```html
<div class="auth-stage">    <!-- 全屏 --zj-pine-800 底 + 噪点 + 径向提亮 -->
  <div class="auth-card">   <!-- 实色暖白卡 + --zj-shadow-lg -->
    ...
  </div>
</div>
```

### 侧边栏

- 底色 `--zj-pine-800`
- 激活项:**4px 左指示条** + `--zj-pine-100` 文字 + 8% 白底
- 菜单分两组(物品/家庭),组间 `.nav-group-label`(11px 全大写)

### 顶栏

- 56px 高
- 左侧家庭名
- 右侧 `.zj-badge` 描边药丸(角色徽章)+ 登出文字按钮

### 全局噪点

```css
body::after {
  content: '';
  position: fixed;
  inset: 0;
  background: url('noise.svg');
  opacity: 0.03;
  pointer-events: none;
}
```

### 可点击表格行

```html
<tr class="table-clickable">
```

```css
.table-clickable { cursor: pointer; }
.table-clickable:hover { background: var(--zj-pine-50); }
```

### 徽章

```html
<span class="zj-badge zj-badge-pine">管理员</span>
<span class="zj-badge zj-badge-ink">只读</span>
<span class="zj-badge zj-badge-plain">已归档</span>
```

### 状态点

```html
<span class="zj-dot zj-dot-pine"></span>     <!-- 正常 -->
<span class="zj-dot zj-dot-warn"></span>     <!-- 警告 -->
<span class="zj-dot zj-dot-danger"></span>   <!-- 错误 -->
<span class="zj-dot zj-dot-off"></span>      <!-- 离线/停用 -->
```

## CSS 架构

```
src/styles/
  tokens.css    # 设计令牌 + Element Plus --el-* 变量覆盖(唯一色源)
  index.css     # 全局样式:导入 tokens.css,应用骨架、通用组件、Element 调制
```

- 组件样式用 `<style scoped>`,引用 `--zj-*` 令牌
- **禁止**在组件里硬编码色值
- **禁止**修改 Element Plus 组件源码

## Element Plus 主题

只覆盖 `--el-*` CSS 变量,不动组件。常用覆盖示例:

```css
:root {
  --el-color-primary: var(--zj-pine-600);
  --el-color-success: var(--zj-pine-600);
  --el-color-warning: var(--zj-warning);
  --el-color-danger: var(--zj-danger);
  --el-text-color-primary: var(--zj-ink-900);
  --el-text-color-regular: var(--zj-ink-600);
  --el-text-color-placeholder: var(--zj-ink-400);
  --el-border-color: var(--zj-line);
  --el-border-radius-base: var(--zj-radius-sm);
}
```

## 改动前自检

- [ ] 没引入新色值,只用现有 `--zj-*` 令牌
- [ ] 没改 Element Plus 源码,只覆盖 `--el-*` 变量
- [ ] 容器圆角 > 内部元素圆角
- [ ] 边框只走 `--zj-line`,发丝级
- [ ] 阴影带松绿/墨色调,不写纯黑
- [ ] 没破坏 `prefers-reduced-motion` 兼容
- [ ] Element Plus JS API 的 CSS 在 `main.ts` 显式 import