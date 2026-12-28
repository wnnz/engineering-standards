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

## 2. 强制复用 `App*` 控件与全局 `ResourceDictionary`

- **业务 View 零裸写模板与裸色值**：
  - 100% 复用项目定义的 `AppButton`、`AppInput`、`AppSelect`、`AppDialog`、`AppCard`、`AppTag`、`AppEmpty`（`UserControl` / `TemplatedControl`）或项目全局命名 `Style` / `Classes`。
  - **严禁在业务 `View.xaml` 中硬编码任何 `#RRGGBB` 颜色、彩色 `LinearGradientBrush` 或临时内联粘贴几十行 `ControlTemplate`**！所有画刷、圆角、字号统一收口到全局 `ResourceDictionary`（Avalonia 配合 `ThemeDictionaries` 适配 `Light`/`Dark`），业务层一律通过 `{DynamicResource ...}` / `{StaticResource ...}` 引用。

---

## 3. 同行控件 100% 等高与文字垂直居中（根治 XAML 头号丑点）

- **根因**：WPF 原生 `TextBox` 默认 `VerticalContentAlignment="Top"`，未定高时文字贴顶，与旁边的 `Button`、`ComboBox` 并排时必然高低错位！
- **根治规范**：
  1. 单行 `App*` 控件（及全局基础输入/按钮 `Style`）统一锁死高度（桌面默认 `36`，紧凑 `28/32`，大号 `40`），强制设置 **`VerticalContentAlignment="Center"`**、**`VerticalAlignment="Center"`**、`Padding="12,0"`（高度已固定时上下 Padding 置 `0`，交由 `VerticalContentAlignment="Center"` 精确居中，防止文字被上下 Padding 挤截断！）。
  2. 多行文本框（`AcceptsReturn="True"`）独立使用多行样式：`Height="Auto"`、`MinHeight="80"`、`VerticalContentAlignment="Top"`、`Padding="12,8"`、`TextWrapping="Wrap"`。
  3. 同行工具栏/搜索栏使用 `<Grid ColumnDefinitions="Auto,*,Auto">` 或水平 `StackPanel`，所有子项 `VerticalAlignment="Center"` 且尺寸档位一致。

---

## 4. 高清防发虚、弹性窗口与桌面性能细节

- **消除 1px 细边框发虚（WPF 必开）**：根窗口开启 `UseLayoutRounding="True"`、`SnapsToDevicePixels="True"` 及 `TextOptions.TextFormattingMode="Display"`。
- **弹性布局与缩放防御**：严禁用 `Canvas` 或写死宽高拼业务布局！主窗口与弹窗必设合理 `MinWidth` / `MinHeight`；`*` 列内的长文本 `TextBlock` 设置 `TextTrimming="CharacterEllipsis"` 并配 `ToolTip`；数值文本开启等宽数字（WPF `Typography.NumeralAlignment="Tabular"` / Avalonia `FontFeatures="tnum"`）且表格数值列右对齐。
- **阴影与渲染性能**：**严禁在 WPF `DataGrid`/`ListBox` 列表行或大量卡片上挂载 `DropShadowEffect`**（会触发软件渲染导致严重掉帧与文字发虚）！统一使用 `1px` 细边框区分层级。
- **无边框窗口与键盘异步闭环**：自定义标题栏（WPF `WindowChrome` / Avalonia `ExtendClientAreaToDecorationsHint`）内的所有交互按钮与窗口三键必须确保命中测试可点击（WPF 必加 `WindowChrome.IsHitTestVisibleInChrome="True"`）；耗时操作一律异步 `Task` / `AsyncRelayCommand` 防卡主线程；弹窗按钮配齐 `IsDefault="True"` (`Enter`) 与 `IsCancel="True"` (`Esc`)。

---

## 5. 机械检查项

检索本次修改的业务 `.xaml` 文件：
- 是否存在硬编码裸 Hex（`"#`）、`LinearGradientBrush` 或非 4pt 栅格的随机 `Margin/Padding`？
- 是否混写了另一 XAML 框架的不兼容语法，或绕过了项目 `App*` 控件与全局样式？
