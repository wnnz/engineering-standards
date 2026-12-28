# 范式 D：面向对象命令式控件树框架（PySide6 / PyQt6 · Qt Widgets · WinForms / wxWidgets）

适用于通过面向对象代码实例化控件并挂载到布局管理器（Layout / Sizer）的桌面框架，核心代表为 **PySide6 / PyQt6 / Qt C++ Widgets**（同范式原则亦适用于 WinForms、wxWidgets、GTK 等）。

---

## 1. 强制复用 `App*` 封装子类与全局主题（严禁满屏内联样式）

- **业务窗口禁裸写原生基础控件并零散设样式**：
  - 业务视图/对话框中严禁直接实例化裸 `QPushButton`、`QLineEdit`、`QComboBox`、`QSpinBox`、`QTableWidget` 并到处粘贴 `.setStyleSheet("...")`。必须 100% 复用项目封装的 `AppButton`、`AppInput`、`AppSelect`、`AppCard`、`AppTable`、`AppDialog`、`AppEmpty` 等子类。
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
  1. 在 `AppButton`、`AppInput`（`QLineEdit`）、`AppSelect`（`QComboBox`）、`AppSpinBox` 基类中按 `size` 直接调用 **`self.setFixedHeight(36)`**（`sm: 28` | `md: 32~36` | `lg: 40`）。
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

- **高 DPI 清晰矢量图标**：严禁用 Emoji 字符串冒充图标！统一用 SVG 资源配合 `QSvgRenderer`（乘以 `devicePixelRatioF()` 渲染高清 `QPixmap` / `QIcon`）或统一线性图标集，固定 `setIconSize(QSize(16, 16))`。
- **在无 CSS Transition 的控件库中实现 150ms 微动效**：
  - QSS 不支持 `transition` 属性！应在 `AppButton` / `AppInput` **基类内部一次性封装**轻量 `QVariantAnimation`（`120~150ms`，`QEasingCurve.Type.OutCubic`）平滑插值背景/边框颜色；禁用态（`not self.isEnabled()`）屏蔽悬停/按压反馈。
- **阴影与表格精修**：
  - **严禁给列表行或大量卡片批量挂载 `QGraphicsDropShadowEffect`**（开销大且易引发局部重绘闪烁），卡片一律用 `1px` 细边框界定。
  - `QTableView` / `QTableWidget` 隐藏粗糙默认网格与左侧行号头（`verticalHeader().setVisible(False)`、`setSelectionBehavior(SelectRows)`、`setFocusPolicy(NoFocus)` 去除丑陋虚线框），数值列显式设 `AlignRight | AlignVCenter`；全局 QSS 定制 `6~8px` 圆角细窄 `QScrollBar`。
- **异步防假死**：所有耗时 I/O 与计算必须放入 `QThread` / `QThreadPool`（`QRunnable`）并通过 `Signal` 回主线程更新 UI，提交期间将 `AppButton` 置为 `loading` 禁用态。

---

## 5. 机械检查项

检索本次修改的业务视图代码：
- 是否绕过 `App*` 裸写了 `QPushButton(` / `QLineEdit(` / `QComboBox(`（或对应框架裸控件）？
- 是否存在未显式调用 `setContentsMargins` 的 `QVBoxLayout` / `QHBoxLayout` / `QGridLayout`？
- 是否存在业务层零散粘贴的 `.setStyleSheet(` 与硬编码裸色值？
