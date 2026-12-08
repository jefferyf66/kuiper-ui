# kuiper-ui

柯伊伯网络 **UI 视觉规范**的可执行部分：设计 Token + 组件样式。

纯 CSS，**无构建、无依赖、无框架绑定**。React / Vue / 原生 HTML 都能直接用。

对应规范：**《柯伊伯 UI 视觉规范》v3.4.0**（29 章 / 77 条验收）。

**本包是唯一真源**：规范页不内嵌任何样式源码，只经 `<link>` 加载本包；章节 → 组件族 → 各系统落地文件见 [`IMPLEMENTATION.md`](./IMPLEMENTATION.md)。

规范正文：https://xguapc2zrc.feishu.cn/page/IYJ5muCngdnhnNaEuykcLPmMntf

---

## 包含什么

| 文件 | 内容 | 大小 |
|---|---|---|
| `theme.css` | 设计 Token（颜色 / 字体与字号 / 间距 / 圆角 / 阴影 / 价格三档），全部以 CSS 变量定义在 `:root` | 2,126 B |
| `components.css` | 组件样式，26 族 / 156 个类名 | 20,276 B |
| `manifest.json` | 版本与逐文件 sha256，用于校验本地副本未被改动 | 515 B |

**不包含**：任何 JS、任何构建配置、任何字体文件（字体走系统字体栈）。

---

## 怎么装

> ⚠️ **不要用 `github:owner/repo` 这种简写**。实测发现 npm 在部分环境下会把它解析成 `ssh://git@github.com/...`，要求本机有 GitHub SSH 私钥——消费方一般没有，会直接装失败。用下面两种显式写法。

### 方式一：tarball 地址（最稳，任何环境都能装）

不经过 git，纯 HTTPS 下载，不需要任何凭据。

```bash
npm install https://github.com/jefferyf66/kuiper-ui/archive/refs/tags/v0.0.10.tar.gz
```

或在 `package.json` 里写死：

```json
{
  "dependencies": {
    "kuiper-ui": "https://github.com/jefferyf66/kuiper-ui/archive/refs/tags/v0.0.10.tar.gz"
  }
}
```

### 方式二：git 依赖（要求 git 能以 https 匿名访问 GitHub）

```bash
npm install git+https://github.com/jefferyf66/kuiper-ui.git#v0.0.10
```

已实测：妙搭云端构建机可装通这类公开 GitHub 的 git 依赖。

**必须带 `#v0.0.10` 这样的 tag**，不要用 `#main`——否则每次构建拿到的样式可能不一样，出问题没法溯源。

### 方式三：直接引用文件（不装 npm）

把 `theme.css` 和 `components.css` 下载到项目里，按顺序引入。

### 实测记录

| 场景 | 结果 |
|---|---|
| `npm install https://.../v0.0.3.tar.gz` | ✅ 装上，7 个文件齐全，sha256 与 manifest 一致 |
| `npm install git+https://...#v0.0.3`（本机无 SSH key） | ❌ npm 转成 ssh 协议，`Permission denied (publickey)` |
| `npm install github:...#v0.0.3` | ❌ 同上 |
| 用装出来的包渲染真实页面 | ✅ 按钮 / 统计卡 / 卡片 / 提示条 / 进度条样式均正确生效 |

**2026-12-03 · `v0.0.2` 复测**：`npm install https://.../v0.0.2.tar.gz` → 6 个文件齐全，`manifest.json` 报 `version 3.4.0 / 25 族 / 150 类名`，`theme.css`（2,126 B）与 `components.css`（20,276 B）的 sha256 与 manifest 逐项一致。

---

## 怎么用

**引用顺序不能颠倒**——`theme.css` 提供变量，`components.css` 消费这些变量。

```html
<link rel="stylesheet" href="/kuiper-ui/theme.css">
<link rel="stylesheet" href="/kuiper-ui/components.css">
```

或走 npm 时：

```js
import 'kuiper-ui/theme.css';
import 'kuiper-ui/components.css';
```

### 示例

```html
<!-- 按钮 -->
<button class="kuiper-btn kuiper-btn--primary">保存</button>
<button class="kuiper-btn kuiper-btn--ghost">取消</button>
<button class="kuiper-btn kuiper-btn--primary kuiper-btn--sm">新建</button>

<!-- 统计卡 -->
<div class="kuiper-metric">
  <div class="kuiper-metric__label">本月销售额</div>
  <div class="kuiper-metric__value">1,234<em>万</em></div>
  <div class="kuiper-metric__foot kuiper-metric__foot--up">+12.3%</div>
</div>

<!-- 卡片 -->
<div class="kuiper-card">
  <div class="kuiper-card__body">
    <div class="kuiper-card__title">商机名称</div>
    <div class="kuiper-card__desc">辅助说明文字</div>
  </div>
</div>
```

---

## 类名体系

命名规则：`kuiper-<族>__<部件>--<变体>`

- `kuiper-btn--primary` = 按钮族的 primary 变体
- `kuiper-card__title` = 卡片族的标题部件

25 个组件族：

`action-bar` · `alert` · `btn` · `card` · `config-card` · `delta` · `dialog` · `empty` · `error` · `error-summary` · `field` · `funnel` · `heatstrip` · `input` · `metric` · `mini-badge` · `progress` · `row` · `select` · `skeleton` · `stepper` · `switch` · `textarea` · `timeline` · 文字工具类（`t-*` / `ink-*` / `ta-*`）

其中 15 族带 `__` 部件，需要按规范的 DOM 结构写，只贴类名不生效。**每个族的正确 DOM 结构以规范正文对应章节为准**，本仓不重复描述。

---

## 硬约束（来自规范，不是建议）

1. **不要在业务代码里复制粘贴这套样式再改值。** 三个系统必须依赖同一个包（验收第 70 条）。要改值 → 改规范 → 发新版 → 升依赖。
2. **页面只允许引用 `kuiper-` 开头的类名**（验收第 68 条），不要在页面里另写一套颜色/圆角/字号。
3. **需要超出规范的样式，先走豁免**，不要私自加到本地。
4. 本仓的 CSS 文件本体必须保持 **0 违规**（验收第 69 条）——所以不接受在包里夹带业务特例。

---

## 版本节奏

- 每次规范改版 → 本仓同步发一个新 tag（`v0.0.3` → `v0.0.4` → …）
- tag 名与规范版本号不要求一致，但 `manifest.json` 里的 `version` 必须是规范版本
- 升级依赖前先看 `manifest.json` 的 sha256，确认拿到的是预期的文件

### 校验本地副本

```bash
node -e "
const m=require('./node_modules/kuiper-ui/manifest.json');
const c=require('crypto'),f=require('fs');
for(const [n,i] of Object.entries(m.files)){
  const h=c.createHash('sha256').update(f.readFileSync('./node_modules/kuiper-ui/'+n)).digest('hex');
  console.log(n, h===i.sha256?'OK':'被改动过');
}"
```

---

## 许可

内部使用（UNLICENSED）。仓库公开仅为便于各系统安装依赖，不代表可对外分发。
