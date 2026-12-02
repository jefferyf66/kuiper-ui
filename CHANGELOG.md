# Changelog

## v0.0.1 — 2026-12-02

首版发布。

- `theme.css`：设计 Token（基础色 / 主色与交互 / 功能色 / 扩展色 / 语义色 / 字体 / 圆角 / 阴影）
- `components.css`：19 族 / 128 个类名
- `manifest.json`：对应《柯伊伯 UI 视觉规范》v3.2.2，含逐文件 sha256

已知边界：

- 19 族中 12 族依赖 `__` 部件 DOM 结构，本版只提供样式，DOM 契约以规范正文为准
- 规范第 13 章 `input` / `switch` 两族的类名在规范内存在 `c-input` / `a-input` 双写法，包内统一为 `kuiper-input` / `kuiper-switch`（规范侧待收敛）
