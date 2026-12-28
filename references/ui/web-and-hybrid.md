# 范式 A：Web 与混合桌面宿主（HTML/CSS · Vue/React · WebView2 / Tauri / Electron）

适用于运行在浏览器或 **WebView2 / Tauri / Electron / Wails** 中的前端 UI 项目。

---

## 1. 视图纯拼装与同行等高 CSS 落地

- **落实总纲“视图纯拼装公理”的 DOM/CSS 判定准则**：
  - 业务页面（`views/ / pages/`）的模板与样式**仅允许编写纯布局定位规则**（`display: flex/grid`、`gap`、网格列宽、页面级分栏）并拼装已封装组件。
  - 业务页面内**严禁出现任何裸原生交互/容器标签**（如 `<button>`、`<input>` [隐藏 `type="file"` 除外]、`<select>`、`<textarea>`、`<dialog>`、`<table>`、`<details>`、`<progress>`），亦**严禁给业务页内的原生 `<div> / <span>` 直接编写控件级视觉外壳（`background`、`border`、`border-radius`、`box-shadow`）或状态伪类（`:hover`、`:active`、`:focus-visible`）去手搓未封装 UI 单元**——命中即按总纲三级归属法则抽离为 `App*` 基础组件、共享业务组件或就近私有子组件。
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

## 3. WebView2 / Electron / Tauri 桌面宿主专属“去网页感”铁律

当页面运行在 **WebView2 / Electron / Tauri** 等桌面客户端中时，额外强制执行以下 5 点：

1. **禁止 UI 壳层文字被刷蓝拖选 & 禁止图片拖出**：
   - 全局工作台壳层（侧栏、顶栏、按钮、Tab、表头、状态栏）设置 `user-select: none; -webkit-user-select: none;`；仅输入框、代码/日志面板与需复制的正文显式开启 `user-select: text;`。
   - 所有 `<img>` 与 `<svg>` 设置 `draggable="false"` 及 `-webkit-user-drag: none;`。
2. **固定工作台视口（App Shell）与细窄滚动条**：
   - `html, body, #app` 锁死 `width: 100vw; height: 100vh; margin: 0; overflow: hidden; overscroll-behavior: none;`；仅主工作区内部面板设 `flex: 1; min-height: 0; overflow-y: auto;`。
   - 定制 `6px` 圆角细滑块滚动条（`::-webkit-scrollbar`），严禁露出粗大粗糙的默认网页滚动条。
3. **无边框自定义标题栏拖拽区隔离（高频点击失效根因）**：
   - 顶栏设置 `-webkit-app-region: drag; app-region: drag;`（或 Tauri `data-tauri-drag-region`）后，**顶栏内一切交互按钮、搜索框、菜单及右上角最小化/最大化/关闭三键必须显式设置 `-webkit-app-region: no-drag; app-region: no-drag;`**！
4. **精准接管浏览器默认右键菜单**：在非编辑/非可复制壳层区拦截浏览器默认 `contextmenu`（防止右键弹出“刷新/检查/另存为”暴露网页身份），**但必须对输入框、代码/日志展示区与详情只读文本保留正常的文本“复制/粘贴”右键能力（或接管为应用级自定义上下文菜单）**，严禁一刀切封死导致用户无法右键复制粘贴！
5. **桌面键盘流**：弹窗必支持 `Escape` 关闭（多层弹窗仅关最顶层），支持桌面快捷键并在 Tooltip 中提示。

---

## 4. 机械检查项

1. 检索业务页面文件（排除基础组件实现目录）确认零裸写交互/结构标签：`<(button|input|select|textarea|dialog|table|details|progress|meter)\b`。
2. 审查业务页面的局部 `<style>` / 原子类名：确认仅含 `flex / grid / gap` 等纯布局定位，零手搓控件外壳与交互伪类定义。
