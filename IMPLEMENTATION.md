# IMPLEMENTATION — 章节 → 组件族 → 落地文件

本文件是《柯伊伯内部应用视觉规范》与三个系统实现之间的**唯一映射表**。
规范正文只写"规格是什么"，**不提供任何可复制的实现代码**；实现只有本仓库一份，落在哪个文件由本表登记。

维护规则：改类库 → 同步改本表；某系统新增实现文件 → 在同一行补登记。**本表未登记的落地文件视为未接入**。

---

## 一、仓库结构

| 文件 | 作用 | 说明 |
|---|---|---|
| `theme.css` | Token 唯一真源 | 色值 / 间距 / 字号 / 圆角 / 阴影变量；不含组件样式 |
| `components.css` | 组件类名唯一真源 | 25 个组件族、150 个类名；只消费 token，不写死色值 |
| `manifest.json` | 版本与指纹 | 版本号、章节数、验收条数、族与类名数量、两份 CSS 的 sha256 |
| `CHANGELOG.md` | 类库变更记录 | 与规范第 28 章版本记录逐版对齐 |
| `IMPLEMENTATION.md` | 本表 | 章节 → 组件族 → 各系统落地文件 |

---

## 二、章节 → 组件族 → 类名入口

"类名入口"指 `components.css` 里的基础类名（`__` 部件与 `--` 变体均挂在它下面）。
规范章节号以 v3.4.0 为准：第 04 色彩 / 05 字体与字号 / 09 布局基础 / 12 按钮 / 13 表单控件 / 14 表格 / 16 统计卡 / 17 卡片与列表 / 18 数据展示 / 20 弹窗与浮层 / 21 空态·错误态·加载态 / 23 流程与进度组件。

| # | 规范章节 | 组件族 | 类名入口 |
|---|---|---|---|
| 1 | 第 04 / 05 / 09 章 | 排版原子（文字 / 文字色 / 对齐） | `.kuiper-t-*`（字号 10–24、字重、单行省略、等宽数字、语义文字色）· `.kuiper-ink-*` · `.kuiper-ta-center` / `.kuiper-ta-right` |
| 2 | 第 12 章 | 按钮 Button | `.kuiper-btn` |
| 3 | 第 13 章 | 输入框 Input | `.kuiper-input` |
| 4 | 第 13 章 | 表单容器 Field | `.kuiper-field` |
| 5 | 第 13 章 | 文本域 Textarea | `.kuiper-textarea` |
| 6 | 第 13 章 | 下拉 Select | `.kuiper-select` |
| 7 | 第 13 章 | 错误摘要 ErrorSummary | `.kuiper-error-summary` |
| 8 | 第 13 章 | 开关 Switch | `.kuiper-switch` |
| 9 | 第 16 章 | 统计卡 Metric | `.kuiper-metric` |
| 10 | 第 25 章 | 分段控件 Segmented | `.kuiper-seg` |
| 10 | 第 17 章 | 卡片 Card | `.kuiper-card` |
| 11 | 第 17 章 | 时间线 Timeline | `.kuiper-timeline` |
| 12 | 第 17 章 | 配置卡 ConfigCard | `.kuiper-config-card` |
| 13 | 第 17 章 | 告警条 Alert | `.kuiper-alert` |
| 14 | 第 14 章 | 键值行 Row | `.kuiper-row` |
| 15 | 第 18 章 | 漏斗 Funnel | `.kuiper-funnel` |
| 16 | 第 18 章 | 环比徽标 Delta | `.kuiper-delta` |
| 17 | 第 18 章 | 活动徽标 MiniBadge | `.kuiper-mini-badge` |
| 18 | 第 18 / 23 章 | 进度条 Progress | `.kuiper-progress` |
| 19 | 第 18 章 | 热力条 HeatStrip | `.kuiper-heatstrip` |
| 20 | 第 10 / 21 章 | 骨架屏 Skeleton | `.kuiper-skeleton` / `.kuiper-skeleton-page` |
| 21 | 第 20 章 | 弹窗 Dialog | `.kuiper-dialog` |
| 22 | 第 20 章 | 操作栏 ActionBar | `.kuiper-action-bar` |
| 23 | 第 21 章 | 空态 Empty | `.kuiper-empty` |
| 24 | 第 21 章 | 错误态 Error | `.kuiper-error` |
| 25 | 第 21 / 23 章 | 步骤条 Stepper | `.kuiper-stepper` |

---

## 三、三个系统的落地文件

每个系统仓库至少要有两处：**token 引入点**（引用本包 `theme.css`，不允许本地再定义变量）与**页面实现目录**（只写类名）。

| 系统 | 妙搭应用 | token 引入点 | 页面实现目录 / 登记文件 | 状态 |
|---|---|---|---|---|
| 柯伊伯大客户 CRM | `app_17f25xdex23` | 仓库内 `shared/theme.css` | 待该仓库登记 | 已接入类库，实现文件待补登记 |
| 合同管理系统 | `app_17ce52xzghc` | 仓库内 `shared/theme.css` | 待该仓库登记 | 已接入类库，实现文件待补登记 |
| 产品报价系统 | `app_17hd0rm8s15` | 仓库内 `shared/theme.css` | 待该仓库登记 | 已接入类库，实现文件待补登记 |
| 视觉规范页（本规范静态页） | `app_17k6s9gn3d3` | `kits/theme.css` | `index.html`（演示，不含样式源码） | 已接入 |

> 上表"待该仓库登记"不是缺漏，而是刻意留白：按规范第 08 章「防漂移四条」第 3 条，各系统的实现文件由各系统自己的 `AGENTS.md` 指向，不在本仓库代填路径，避免本表与实际目录结构脱节。各系统首次接入时把路径补进本行即可。

---

## 四、接入与自检

1. **取包**：`https://github.com/jefferyf66/kuiper-ui/archive/refs/tags/v0.0.10.tar.gz`
   不要用 `github:` 简写或 `git+https` —— 无凭据环境会被解析成 SSH 链接而直接安装失败。
2. **引入**：入口先 `theme.css`、后 `components.css`，顺序不可颠倒（类库消费 token）。
3. **自检**：`node scripts/visual-lint.mjs --scope app <目录>`，新增文件必须 0 违规，不允许挂基线豁免。

---

## 五、与规范页面的关系

- 规范正本（页面）：https://xguapc2zrc.feishu.cn/page/IYJ5muCngdnhnNaEuykcLPmMntf
- 规范页通过 `<link>` 加载本仓库发布的 `theme.css` / `components.css`，**页面内不含任何样式源码**，因此页面演示与开发拿到的包永远同源。
- 改规范 = 先改本仓库并打 tag → 再重发规范页；`manifest.json` 的 `version` 必须与规范页版本一致，不一致不得发包。
