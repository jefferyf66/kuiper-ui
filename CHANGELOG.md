# Changelog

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
