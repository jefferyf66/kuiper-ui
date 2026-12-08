# Changelog

## v0.0.7 — 2026-12-08

对应《柯伊伯 UI 视觉规范》**v3.4.48**（30 章 / 87 条验收）。本版把「规格 ↔ 渲染」对照里 B 类的取值落到类库：**第一次给本包加了宽度断点**，并让进度条 / 热力条 / 空态回到四档圆角与文字形态。

**`components.css` 17,518 B → 19,052 B**：

- **新增移动端断点 `@media (max-width:767px)`**（本包此前唯一的一条 `@media` 是 `prefers-reduced-motion`，没有任何宽度断点）——规范各章的移动档在类库层原本**全部失效**，窄屏直接吃桌面值，这是「窄屏字大、按钮过大」的直接原因。本版落四组：统计卡数值 24 → 20（`em` 单位 12 → 11）、统计卡标签 12 → 11；`.kuiper-btn` 视觉 40 / 字号 13（次按钮档）、`--primary` 视觉 44 / 字号 14、`--sm` 视觉 40 / 字号 13、`--icon` 视觉盒 40×40。命中区 ≥44×44 由使用方 padding 撑开，**不放大视觉高度**。
- **进度条圆角 4px → `var(--r-pill)`**（4 处：`--progress` / `--slim` / `__bar` / `__bar--good`）。规范第 16 / 18 / 23 章进度条一律 999px 胶囊。
- **热力条圆角 4px → `var(--r-ctl)`**（5 处）。色块类取控件档，不再写字面值。
- **错误摘要左色条 3px → 4px**：与第 07 章「唯一例外：左色条 4px」对齐，全端同值。
- **空态改为纯文字**：新增 `.kuiper-empty__title`（14 / 600 / `--ink`），`__text` 13 → 12。规范 v3.4.48 起空态不放图标，此前类库只有 `__text` 一层、图标由页面自贴 SVG 且无人约束尺寸（规范写 24、渲染出 48 的根因）。
- **骨架屏补回扫光动画**：v3.4.44 起规范要求微光扫过（`--dur-shimmer` 1.4s 线性无限、减动态静止），本包此前缺 `@keyframes` 与 `animation`，本版一并补上（`__skeleton` 圆角同时由 8px 改 `var(--r-ctl)`、`__skeleton-page` 改 `var(--r-card)`）。

**`theme.css` 2,888 B → 2,902 B**：值不变，与 `spec-app` 发布包对齐写法（`.` 秒写法）+ 作用域类补 `--dur-shimmer`。
**`manifest.json`**：版本 3.4.48、类名 150 → 151（新增 `kuiper-empty__title`）、两份 CSS 的 bytes 与 sha256 同步。

**升级动作**：替换包版本即可。业务仓如有自写移动端断点（覆盖统计卡 / 按钮字号），先删掉再引用本包，否则两处互相覆盖；空态页面若自贴了图标，按新条文删掉图标、补 `__title`。

## v0.0.6 — 2026-12-08

对应《柯伊伯 UI 视觉规范》**v3.4.47**（30 章 / 87 条验收）。本版只补正本已登记、但类库一直缺值的 token，**不新增类名、不改任何既有值**，页面不引用新 token 时视觉零变化。

**Token 补 9 支**（`theme.css` 2,541 B → 2,888 B；`components.css` 不变）：

- **圆角 3 → 4**：新增 `--r-circle:50%`。正本圆角表四档（4 / 8 / 999 / 50%）此前类库只有前三支，50% 档代码里只能退回框架内置 `rounded-full`——这是「有档无 token」的根因。现在四档各有一支：`--r-ctl` / `--r-card` / `--r-pill` / `--r-circle`，对应 `rounded-sm` / `rounded-lg` / `rounded-pill` / `rounded-circle`。
- **动效 4 支**：`--dur-fast:120ms`、`--dur-base:150ms`、`--ease-standard:ease`、`--dur-shimmer:1.4s`。正本第 08 章登记了前三支的名字、逐条只写「查第 07 章」，而第 07 章给的是「过渡统一 0.12–0.15s ease」一个区间，没拆两支取值——**`--dur-fast` / `--dur-base` 的 120 / 150 就是该区间的两支落值**，`--ease-standard` 取区间里明写的 `ease`，`--dur-shimmer` 取正本「1.4s、线性、无限」。正本同批把这四个值写进条文，类库不再独自持有取值。
- **层级 5 支**：`--z-base:0`、`--z-float:10`、`--z-watermark:45`、`--z-nav:50`、`--z-overlay:60`。前三档与顶栏档取自正本第 07 章层叠优先级原值；`--z-overlay:60` 取自第 20 章「底部抽屉…层级高于主导航 60」——该值此前只出现在第 20 章正文、没进第 07 章层叠序列，本版起两支同源。

**升级动作**：替换包版本即可。业务仓如有 `@theme` 映射段，按需补 `--radius-circle` → `var(--r-circle)`（正本写法条⑥要求四支齐）；动效与层级按 `--duration-*` / `--z-index-*` 或自定义前缀接线，**不得在业务仓另定义同义 token**（双源一开收不回来）。

## v0.0.5 — 2026-12-04

对应《柯伊伯 UI 视觉规范》**v3.4.1**（29 章 / 77 条验收）。规范本版修正了自身四处自相矛盾、补了两处缺失定义，本包随之同步。

**Token 补 2 项**（`theme.css` 2,388 B → 2,541 B；`components.css` 不变）：

- 新增 `--mask:rgba(50,51,56,.42)`。规范 ch04 透明度档位表此前把 `/40` 写成「弹窗遮罩唯一取值」，与 ch07 / ch10 的 `rgba(50,51,56,.42)` 冲突；v3.4.1 起遮罩统一取 `--mask`，`/40` 只留漏斗阶段色第 1 档。**实现口径**：弹窗 / 抽屉 / 底部面板的遮罩一律 `background: var(--mask)`，不写斜杠透明度。
- 新增 `--sh-float:0 4px 12px rgba(50,51,56,.12)`。浮层（下拉面板 / Popover / 右键菜单）此前各自重复写字面值，v3.4.1 起统一取 `--sh-float`。

**同步修正**：`spec-app` 发布包的 `kits/theme.css` 与本源文件同源对齐（此前发布包缺 `--bright-blue-deep`，导致「页面与发布包同源」断开）。现在两份 `theme.css` / `components.css` 字节级一致。

升级动作：替换包版本即可，视觉零变化（新增的只是语义 token，既有字面值不变）。

---

## v0.0.4 — 2026-12-03

对应《柯伊伯 UI 视觉规范》**v3.4.0**（29 章 / 77 条验收），规范版本不变。

**Token 补 1 项**（`theme.css` 2,126 B → 2,388 B；`components.css` 不变）：

- 新增 `--bright-blue-deep:#2B6FD6`（扩展色深档）。依据规范 ch15 徽标文字色规则：`--bright-blue #579BFC` 白字对比度 2.80、深字 4.50，余量薄，正文文字一律改用深档 `#2B6FD6`。此前各系统只能借 `--tp-cost`（同值、异语义）承接，语义借用破坏真源唯一性；本版起以同名语义 token 承接。
- `manifest.json` 的 `files.theme.css` 字节数与 `sha256` 同步更新；`version` 仍为 `3.4.0`（规范版本未变，发包合法性判据不变）。

升级动作：替换包版本即可；系统内 `--bright-blue-deep` 别名由 `var(--tp-cost)` 改指 `var(--bright-blue-deep)`，视觉零变化。

---

## v0.0.3 — 2026-12-03

对应《柯伊伯 UI 视觉规范》**v3.4.0**（29 章 / 77 条验收）。

本版**不改样式**（`theme.css` 2,126 B、`components.css` 17,518 B、两份 sha256 与 v0.0.2 完全一致）。变的是**真源方向**：类库从"由规范页抽取的产物"变成"唯一真源"。

- 规范页不再内嵌任何样式源码，改为 `<link>` 加载本包 `theme.css` / `components.css`——页面演示与开发拿到的包永远同源，页面里没有可改的样式
- 新增 `IMPLEMENTATION.md`：章节 → 组件族 → 类名入口 → 三系统落地文件的唯一映射表；规范正文不再提供可复制的实现代码，只给文件位置
- `manifest.json` 的 `version` 与规范页版本绑定：两者不一致即发布包不合法，不得发包
- `package.json` `files` 纳入 `IMPLEMENTATION.md`

升级动作：替换包即可，无需改业务代码；随后核对 `manifest.json` `version` 是否为 `3.4.0`。

---

## v0.0.2 — 2026-12-03

对应《柯伊伯 UI 视觉规范》**v3.3.0**（29 章 / 77 条验收）。

**Token 补全**（`theme.css`，1,137 B → 2,126 B）

- 间距 13 档：`--sp-4` … `--sp-40`
- 字号 9 档：`--fs-10` … `--fs-24`
- 阴影新增 `--sh-panel`
- 价格三档新增 `--tp-fill-1` / `--tp-fill-3`
- 新增 `.kuiper-scope`（Portal 重挂载浮层的变量作用域）

此前版本的 `theme.css` 只有颜色 / 字体 / 圆角 / 部分阴影，缺 `--sp-*` 与 `--fs-*`——照规范示例写页面会拿到空值。本版补齐。

**组件族扩容**（`components.css`，15,161 B → 17,518 B；19 族 / 128 类名 → 25 族 / 150 类名）

- 新增 `kuiper-field`（表单容器）、`kuiper-textarea`（文本域）、`kuiper-select`（下拉）、`kuiper-error-summary`（错误摘要）
- 新增 `kuiper-empty`（空态，含 `--chart` 变体）、`kuiper-error`（错误态）
- 类库覆盖范围以 `manifest.json` 的 `families` / `class_names` 为准

**类名收敛**

- 清除 `a-` 前缀残留：`a-input` / `a-switch` / `a-dialog` / `a-btn-default` 统一为 `kuiper-input` / `kuiper-switch` / `kuiper-dialog` / 无附加类
- 类库内裸类名 `.row` / `.rl` / `.rv` / `.up` / `.down` 改为三段式 `kuiper-config-card__row` 等，消除全局命名污染

**移除的已知边界**

- 旧版记录的「规范第 13 章 `input` / `switch` 存在 `c-` / `a-` 双写法」已收敛，规范侧不再有第二套前缀

---

## v0.0.1 — 2026-12-02

首版发布。

- `theme.css`：设计 Token（基础色 / 主色与交互 / 功能色 / 扩展色 / 语义色 / 字体 / 圆角 / 阴影）
- `components.css`：19 族 / 128 个类名
- `manifest.json`：对应《柯伊伯 UI 视觉规范》v3.2.2，含逐文件 sha256

已知边界：

- 19 族中 12 族依赖 `__` 部件 DOM 结构，本版只提供样式，DOM 契约以规范正文为准
- 规范第 13 章 `input` / `switch` 两族的类名在规范内存在 `c-input` / `a-input` 双写法，包内统一为 `kuiper-input` / `kuiper-switch`（规范侧待收敛）
