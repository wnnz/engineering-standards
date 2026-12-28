# 范式 C：XAML / XML 声明式模板桌面框架（WPF · Avalonia UI · WinUI 3 · MAUI）

适用于使用 XAML 描述界面树与样式模板的桌面/跨平台框架（**WPF**、**Avalonia UI**、**WinUI 3**、**.NET MAUI**）。

---

## 1. 先验铁律：严禁跨框架混写 XAML 语法！

动工前**必须先检查 `.csproj`**（确认是 `<UseWPF>true</UseWPF>`、`Avalonia.*`、`Microsoft.WindowsAppSDK` 还是 `UseMaui`），避开 AI 头号编译报错重灾区：

| 特性 | **WPF** 正确写法 | **Avalonia UI / WinUI 3** 正确写法 |
| :--- | :--- | :--- |
| **容器间距** | WPF 原生 `StackPanel`/`Grid` **无 `Spacing` 属性**（除非项目已封装附加属性）！使用子项单向 4pt 栅格 `Margin="0,0,8,0"` | 原生直接优先使用 `<StackPanel Spacing="8">`、`<Grid RowSpacing="16" ColumnSpacing="12">` |
| **状态样式与触发器** | 使用 `<Style TargetType="...">` + `<Style.Triggers><Trigger Property="IsMouseOver" Value="True">` | Avalonia 使用类 CSS 选择器：`<Style Selector="Button.primary:pointerover /template/ ContentPresenter">`（严禁在 Avalonia 写 WPF `Style.Triggers`！） |
| **控件圆角** | WPF 原生 `Button`/`TextBox` **无顶层 `CornerRadius` 属性**！必须通过 `App*` 封装或全局 `Style` 模板内的 `Border CornerRadius="{StaticResource RadiusSm}"` 实现 | 原生控件与 `Border` 直接支持 `CornerRadius="{StaticResource RadiusSm}"`，外层容器注意 `ClipToBounds="True"` |
| **矢量图标** | `<Path Data="{StaticResource IconSearchGeometry}" Stretch="Uniform" Width="16" Height="16"/>` | `<PathIcon Data="{StaticResource IconSearchGeometry}" Width="16" Height="16"/>` |
| **微动效实现** | 在 `App*` 模板 `Triggers` / `VisualStateManager` 中用 `ColorAnimation` / `DoubleAnimation` (`0:0:0.15`) | Avalonia 直接在基础 `Style` 中配置 `<Transitions><BrushTransition ... Duration="0:0:0.15"/></Transitions>` |

---

## 2. 视图纯布局拼装公理与全局 `ResourceDictionary`

- **按 XAML 结构特征封闭封装（拒绝只封装少数点名控件）**：
  - 业务 `View.xaml` / `Window.xaml` 的唯一职责是利用 `Grid / StackPanel / DockPanel` 做纯布局划分并拼装已封装控件。
  - **逆否触发红线**：一旦发现正在业务 `View.xaml` 中用裸 `<Border>` + 边框/圆角/背景画刷 + 交互触发器去手工搭某个通用视觉容器、某类交互控件或重复的“标签+输入+校验”结构——**无论该 UI 单元属于什么类型，均不得直接裸写在业务 View 中**！无业务耦合的通用 UI 机制必须复用或先抽离为标准 `App*` 控件（`TemplatedControl / UserControl`）或全局命名 `Style`；出现 `>= 2` 次或具独立领域语义的业务块抽离为共享业务 `UserControl`（不占 `App*` 前缀）；单窗口超 `250~300` 行的局部专属面板拆为就近私有子 `UserControl`。
- **业务 View 零裸色值与零内联模板**：
  - **严禁在业务 `View.xaml` 中硬编码任何 `#RRGGBB` 颜色、彩色 `LinearGradientBrush` 或临时内联粘贴 `ControlTemplate`**！所有画刷、圆角、字号统一收口到全局 `ResourceDictionary`（Avalonia 配合 `ThemeDictionaries` 适配 `Light`/`Dark`），业务层一律通过 `{DynamicResource ...}` / `{StaticResource ...}` 引用。

---

## 3. 同行单行控件 100% 等高与文字垂直居中（根治 XAML 头号丑点）

- **根因**：WPF 原生输入类控件默认 `VerticalContentAlignment="Top"`，未定高时文字贴顶，与同行触发/选择控件并排时必然高低错位！
- **根治规范**：
  1. 一切单行交互 `App*` 控件（及全局基础单行控件 `Style`）统一锁死高度 Token，并强制声明 **`VerticalContentAlignment="Center"`**、**`VerticalAlignment="Center"`**、`Padding="12,0"`（定高后上下 Padding 置 `0` 交由 `VerticalContentAlignment` 精确居中，避免文字被上下内边距挤截断）。
  2. 多行输入控件（`AcceptsReturn="True"`）独立使用多行样式：`Height="Auto"`、`MinHeight="80"`、`VerticalContentAlignment="Top"`、`Padding="12,8"`、`TextWrapping="Wrap"`。
  3. 同行容器使用 `<Grid ColumnDefinitions="Auto,*,Auto">` 或水平 `StackPanel`，所有子项保持 `VerticalAlignment="Center"` 且处于同一尺寸档位。

---

## 4. 高清防发虚、弹性窗口与桌面性能细节

- **消除 1px 细边框发虚（WPF 必开）**：根窗口开启 `UseLayoutRounding="True"`、`SnapsToDevicePixels="True"` 及 `TextOptions.TextFormattingMode="Display"`。
- **弹性布局、分栏局部独立滚动与缩放防御**：
  - 严禁用 `Canvas` 或写死宽高拼业务布局！主窗口与弹窗必设合理 `MinWidth` / `MinHeight`；`*` 列内的长文本 `TextBlock` 设置 `TextTrimming="CharacterEllipsis"` 并配 `ToolTip`；数值文本开启等宽数字（WPF `Typography.NumeralAlignment="Tabular"` / Avalonia `FontFeatures="tnum"`）且表格数值列右对齐。
  - **局部独立滚动铁律（严禁在垂直 `StackPanel` 内放滚动列表，严禁整窗大 `ScrollViewer` 一锅炖）**：垂直 `StackPanel` 会以 `PositiveInfinity`（无限高）测量子项，导致内部的 `ScrollViewer / DataGrid / ListBox` 滚动条彻底失效且 UI 虚拟化崩溃！并列多栏或含长内容的工作区**外层必须使用 `Grid`（划分 `Auto` 固定头尾与 `*` 有界主行，多列共享该 `*` 行高度）或 `DockPanel`**，仅在需要滚动的那一列/卡片内部放置独立 `ScrollViewer / DataGrid / ListBox`（同行异构卡片可通过 `MaxHeight` 封顶触发卡内滚动），确保滚动长列表时旁边的表单、目录树或指标卡纹丝不动！
- **阴影与渲染性能**：**严禁在 WPF `DataGrid`/`ListBox` 列表行或大量卡片上挂载 `DropShadowEffect`**（会触发软件渲染导致严重掉帧与文字发虚）！统一使用 `1px` 细边框区分层级。
- **无边框窗口与键盘异步闭环**：自定义标题栏（WPF `WindowChrome` / Avalonia `ExtendClientAreaToDecorationsHint`）内的所有交互按钮与窗口三键必须确保命中测试可点击（WPF 必加 `WindowChrome.IsHitTestVisibleInChrome="True"`）；耗时操作一律异步 `Task` / `AsyncRelayCommand` 防卡主线程；弹窗按钮配齐 `IsDefault="True"` (`Enter`) 与 `IsCancel="True"` (`Esc`)。

---

## 5. 机械检查项

检索本次修改的业务 `.xaml` 文件：
- 业务 View 是否仅含布局面板与已封装控件调用，零手搓带视觉外壳/交互触发器的裸 `<Border>` 块、零裸 Hex 色值（`"#`）、零 `LinearGradientBrush` 及非 4pt 栅格 `Margin/Padding`？
- 是否确认零跨框架（WPF vs Avalonia/WinUI）不兼容语法混写？
