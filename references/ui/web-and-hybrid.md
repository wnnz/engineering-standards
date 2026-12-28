# 范式 A：Web 与混合桌面宿主（HTML/CSS · Vue/React · WebView2 / Tauri / Electron）

## 1. 视图纯拼装与同行等高 CSS 落地

- **DOM/CSS 纯拼装边界**：业务页面（`views/ / pages/`）仅允许编写 `display: flex/grid`、`gap`、列宽等纯布局规则；**严禁在业务页直接出现裸交互/容器标签**（`<button>`、`<input>` [隐藏 `type="file"` 除外]、`<select>`、`<textarea>`、`<dialog>`、`<table>`、`<details>`、`<progress>`），亦**严禁给业务页原生 `<div> / <span>` 直接写控件级外壳（`background / border / border-radius / box-shadow`）或状态伪类（`:hover / :active / :focus-visible`）**——命中即按总纲三级法则抽离封装。
- **CSS 变量锁死一切单行交互控件高度**：
  ```css
  :root {
    --control-h-sm: 28px;
    --control-h-md: 36px; /* 触控场景切换为 44px */
    --control-h-lg: 40px; /* 触控场景切换为 48px */
  }
  ```
  一切单行可交互组件/触发器根元素统一设置 `box-sizing: border-box; height: var(--control-h-md); display: inline-flex; align-items: center;`，内部原生输入节点设 `height: 100%; border: none; background: transparent; outline: none;`。
- **Web 排版防崩与零抖动关键属性**：紧凑固有宽度控件/图标/指示器必加 `flex-shrink: 0; white-space: nowrap;`；Flex/Grid 自适应文本父级必加 `min-width: 0;`（单行省略 `overflow: hidden; text-overflow: ellipsis; white-space: nowrap;`，长无空格串用 `overflow-wrap: anywhere;`）；一切纵向对比或动态数值加 `font-variant-numeric: tabular-nums;`；媒体图片配明确宽高比与 `object-fit: cover;`；常态预留 `border: 1px solid transparent` 或用 `box-shadow` 绘制聚焦/选中环，杜绝状态切换 `1px` 抖动。
- **打通局部独立滚动的 CSS 有界高度链（根治写了 `overflow-y: auto` 依旧整页滚动的头号 Bug）**：
  - **Flex / Grid 分栏与同行封顶卡片**：由于 Flex/Grid 子项默认 `min-height: auto` 会被长内容无限撑高，**从视口定高根容器（如 `height: 100dvh`）或行高封顶容器（`height / max-height`）向下的每一层中间 Flex/Grid 容器，都必须显式声明 `min-height: 0;`（横向并列同步加 `min-width: 0;`）与 `overflow: hidden;`**，最终在目标长内容子面板内部滚动体上设置 `flex: 1; min-height: 0; overflow-y: auto; overscroll-behavior: contain;`！
  - **长文档流中的侧栏粘性锚定**：当主列采用页面滚动时，并列短辅助栏设置 `align-self: start; position: sticky; top: 16px; max-height: calc(100dvh - 32px); overflow-y: auto;`（注意：**`sticky` 元素的任何祖先节点严禁设置 `overflow: hidden / auto / scroll`**，否则 `sticky` 会彻底失效！）。

---

## 2. 微动效与层级收敛

- **禁止 `transition: all`**：精确声明过渡属性：
  ```css
  transition: background-color 150ms ease, border-color 150ms ease,
              color 150ms ease, box-shadow 150ms ease, transform 100ms ease;
  ```
- **安全按压与无障碍**：
  - 仅未禁用的独立按钮允许 `.app-btn:active:not(:disabled) { transform: scale(0.98); }`；`:disabled` 与加载态必须 `cursor: not-allowed` 且屏蔽 hover/active 变化。
  - 使用 `:focus-visible` 提供主色边框 + `0 0 0 3px` 柔和聚焦光晕；遵循 `@media (prefers-reduced-motion: reduce)` 降级位移过渡。
- **收敛 `z-index`**：吸顶表头/栏 `10` | 下拉菜单/Popover/Tooltip `100` | 抽屉/遮罩弹窗 `1000` | 全局 Toast `1100`（严禁随手写 `99999`）。

---

## 3. WebView2 / Electron / Tauri 桌面宿主 CSS/DOM 落地

1. **禁文本刷蓝与禁图片拖出**：壳层与控件设 `user-select: none; -webkit-user-select: none;`（仅输入框、代码/日志与可复制详情显式 `user-select: text;`）；所有 `<img> / <svg>` 设 `draggable="false"` 及 `-webkit-user-drag: none;`。
2. **固定视口与细滚动条**：`html, body, #app` 设 `width: 100vw; height: 100vh; margin: 0; overflow: hidden; overscroll-behavior: none;`；全局定制 `::-webkit-scrollbar` 为 `6px` 圆角细滑块。
3. **自定义标题栏拖拽隔离**：顶栏设 `-webkit-app-region: drag; app-region: drag;`（Tauri 用 `data-tauri-drag-region`）后，**顶栏内一切交互控件与窗口控制三键必设 `-webkit-app-region: no-drag; app-region: no-drag;`**。
4. **精准接管右键菜单**：在非编辑壳层区 `contextmenu` 调用 `e.preventDefault()` 屏蔽浏览器原生刷新/检查菜单，**但对输入框、代码/日志与详情文本区保留“复制/粘贴”右键能力（或接管为应用级菜单）**。
5. **多层浮层 `Escape` 栈管理**：监听 `Escape` 时仅关闭最顶层激活浮层/弹窗。

---

## 4. 机械检查项

1. 检索业务页面文件（排除基础组件实现目录）确认零裸写交互/结构标签：`<(button|input|select|textarea|dialog|table|details|progress|meter)\b`。
2. 审查业务页面的局部 `<style>` / 原子类名：确认仅含 `flex / grid / gap` 等纯布局定位，零手搓控件外壳与交互伪类定义。
