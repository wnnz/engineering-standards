# 范式 A：Web 与混合桌面宿主（HTML/CSS · Vue/React · WebView2 / Tauri / Electron）

适用于运行在浏览器或 **WebView2 / Tauri / Electron / Wails** 中的前端 UI 项目。

---

## 1. 组件复用与同行像素级等高

- **业务页禁写裸原生表单标签**：在 `App*`（或项目基础 UI 组件目录）之外，严禁裸写 `<button>`、`<input>`（隐藏的 `<input type="file" hidden>` 除外）、`<select>`、`<textarea>`。
- **CSS 变量锁死单行高度**：
  ```css
  :root {
    --control-h-sm: 28px;
    --control-h-md: 36px; /* 触控端场景切换为 44px */
    --control-h-lg: 40px; /* 触控端场景切换为 48px */
  }
  ```
  `AppButton`、`AppInput`、`AppSelect` 根容器统一声明 `box-sizing: border-box; height: var(--control-h-md); display: inline-flex; align-items: center;`，内部原生 `<input>` 设 `height: 100%; border: none; background: transparent; outline: none;`，彻底消除浏览器默认 `line-height` 与 `border` 计算差异。
- **防挤压、长文本截断与数字等宽**：
  - 按钮、图标、状态标签必加 `flex-shrink: 0; white-space: nowrap;`。
  - Flex/Grid 自适应文本容器必加 `min-width: 0;`，单行省略 `overflow: hidden; text-overflow: ellipsis; white-space: nowrap;`，长路径/URL 使用 `overflow-wrap: anywhere;`。
  - 金额、计数、表格数值、时间必加 `font-variant-numeric: tabular-nums;`；图片必配明确尺寸/`aspect-ratio` + `object-fit: cover;`。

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
4. **屏蔽浏览器默认右键菜单**：非输入区拦截默认 `contextmenu`（或替换为应用自定义菜单），防止右键弹出“刷新/检查/另存为”暴露网页身份。
5. **桌面键盘流**：弹窗必支持 `Escape` 关闭（多层弹窗仅关最顶层），支持桌面快捷键并在 Tooltip 中提示。

---

## 4. 机械检查项

检索本次修改的业务视图文件（排除基础组件实现目录）中是否存在违规裸标签：`<(button|input|select|textarea)\b`。
