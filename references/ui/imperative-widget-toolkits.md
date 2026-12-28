# 范式 D：面向对象命令式控件树框架（PySide6 / PyQt6 · Qt Widgets · WinForms / wxWidgets）

适用于通过面向对象代码实例化控件并挂载到布局管理器（Layout / Sizer）的桌面框架，核心代表为 **PySide6 / PyQt6 / Qt C++ Widgets**（同范式原则亦适用于 WinForms、wxWidgets、GTK 等）。

---

## 1. 视图纯布局拼装公理与全局主题（严禁业务层手搓裸控件与内联样式）

- **按控件特征封闭封装（绝不靠组件名单穷举）**：
  - 业务窗口/页面类中只允许通过 `QVBoxLayout / QHBoxLayout / QGridLayout` 进行纯空间排布并装配已封装组件。
  - **逆否触发红线**：凡在业务窗口代码中直接实例化底层裸控件并为其附加视觉外壳（背景、边框、圆角、`.setStyleSheet(...)`）、自定义绘制（`paintEvent`）、鼠标悬停按压事件或重复的复合子布局样板——**不论该 UI 单元叫什么名字**，一律禁止直接裸写在业务窗口里！无特定业务逻辑的通用 UI 控件与容器必须 100% 复用或先封装为标准 `App*` 子类；出现 `>= 2` 次或具独立领域语义的业务块主动提炼为共享业务 `QWidget`（不挂 `App*` 前缀）；单窗口超过 `250~300` 行的局部区块拆为就近私有子 Widget。
- **动态属性驱动全局 QSS，杜绝父级内联污染**：
  - Qt 中对父容器写无选择器的 `setStyleSheet("background: ...")` 会级联污染所有子控件（甚至毁掉滚动条与下拉菜单）！
  - 统一加载全局主题 QSS，通过控件类名或动态属性区分变体（如 `btn.setProperty("variant", "primary")` 配合 QSS `AppButton[variant="primary"]`；动态改属性后调用 `w.style().unpolish(w); w.style().polish(w)`）。
- **自定义 `QWidget` 容器必开样式背景属性（极高频失效坑点）**：
  - 任何直接继承 `QWidget` 的自定义容器（如 `AppCard`、`AppToolbar`、`AppTag`）若需生效 QSS 的 `background-color`、`border` 和 `border-radius`，**必须在 `__init__` 中开启**：
    ```python
    self.setAttribute(Qt.WidgetAttribute.WA_StyledBackground, True)
    ```
    （或继承 `QFrame`），否则圆角与背景在 Qt 中完全不渲染！

---

## 2. 同行控件 100% 像素级高度对齐（避开 QSS 盒模型陷阱）

- **核心陷阱**：Qt QSS 盒模型默认是 **content-box**！在 QSS 里写 `height: 36px; padding: 6px 12px; border: 1px solid ...` 会使真实高度膨胀为 `50px`，而不同控件边框和默认内边距不同，导致同行按钮与输入框高低不齐！
- **根治方案（代码锁死 `FixedHeight` + QSS 零垂直 Padding）**：
  1. 在**所有单行可交互 `App*` 控件基类**中按 `size` 直接调用 **`self.setFixedHeight(...)`** 绑定场景高度阶梯。
  2. 全局 QSS 中**严禁对单行控件写 `height` 和垂直方向的 `padding-top / padding-bottom`**，仅声明水平内边距：`padding: 0px 12px;`。
  3. 同行 `QHBoxLayout` 保持垂直居中（`Qt.AlignmentFlag.AlignVCenter`），即可实现任意单行控件并排 **100% 像素级等高**！

---

## 3. 清零布局隐式默认边距（4pt 栅格落地的生命线）

- **核心陷阱**：Qt 的 `QVBoxLayout`、`QHBoxLayout`、`QGridLayout`、`QFormLayout` 默认自带**操作系统相关的 `9px` 或 `11px` `contentsMargins` 及 `6px` `spacing`**！嵌套两三层布局不手动清零，界面间距就会变成混乱的 `11px / 22px / 33px`！
- **铁律**：**每创建一个 `QLayout`，必须紧接着显式调用 `setContentsMargins` 与 `setSpacing`**：
  - 内部嵌套布局一律清零外边距：`layout.setContentsMargins(0, 0, 0, 0)`，仅设 `layout.setSpacing(8)`（或 `4 / 12 / 16 / 24`）。
  - 仅在视图根容器或 `AppCard` 外层设 `setContentsMargins(16, 16, 16, 16)` 或 `(24, 24, 24, 24)`。
  - 弹性挤压控制：按钮设 `QSizePolicy.Policy.Fixed` 防止被拉长变形，自适应留白用 `layout.addStretch(1)`。

---

## 4. 高分屏矢量图标、细腻微动效与表格精修

- **高 DPI 矢量图标**：使用 SVG 资源配合 `QSvgRenderer`（乘以 `devicePixelRatioF()` 渲染高清 `QPixmap / QIcon`）或统一线性矢量图标库，显式固定 `setIconSize`。
- **在无 CSS Transition 的控件库中实现 150ms 微动效**：
  - QSS 不支持 `transition` 属性！应在**可交互 `App*` 控件基类内部一次性封装**轻量 `QVariantAnimation`（`120~150ms`，`QEasingCurve.Type.OutCubic`）平滑插值背景/边框/透明度；禁用态（`not self.isEnabled()`）直接跳过动画并设禁用指针。
- **分栏局部独立滚动与表格精修（严禁整窗大滚动条一锅炖）**：
  - **局部滚动隔离**：在水平并列布局（`QHBoxLayout / QSplitter / QGridLayout`）中，若某一列/某张卡片含动态长内容（长表单、日志流、列表、卡片组），**必须仅为该高内容面板单独配置 `QScrollArea`（必设 `setWidgetResizable(True)` 与 `QFrame.Shape.NoFrame`）或使用自带视口滚动的 `QListView / QTreeView / QTableView`（同行卡片组设合理 `setMaximumHeight` 封顶）**，绝对禁止在主窗口最外层套全局 `QScrollArea` 导致滚动时把侧栏、工具栏与隔壁短组件一起滚出视野！
  - **阴影与表格去噪**：**严禁给列表行或大量卡片批量挂载 `QGraphicsDropShadowEffect`**，卡片一律用 `1px` 细边框界定；`QTableView / QTableWidget` 隐藏粗糙纵向网格与左侧行号头（`setShowGrid(False)` 配合极淡水平线、`verticalHeader().setVisible(False)`、`setSelectionBehavior(SelectRows)`、`setFocusPolicy(NoFocus)` 去虚线框），数值列显式设 `AlignRight | AlignVCenter`；全局 QSS 定制 `6~8px` 圆角细窄 `QScrollBar`。
- **异步防假死**：所有耗时 I/O 与计算必须放入 `QThread` / `QThreadPool`（`QRunnable`）并通过 `Signal` 回主线程更新 UI，提交期间将 `AppButton` 置为 `loading` 禁用态。

---

## 5. 机械检查项

检索本次修改的业务视图代码：
- 业务窗口/页面类中是否仅包含 `QLayout` 排布与已封装组件装配，**零裸实例化的底层原生交互/容器控件（`Q*`）、零局部 `.setStyleSheet(`、零业务层手写 `paintEvent` 与裸色值**？
- 每个新建的 `QVBoxLayout / QHBoxLayout / QGridLayout / QFormLayout` 是否均已显式配对调用 `setContentsMargins` 与 `setSpacing`？
