# 范式 B：代码优先流式 / 声明式 GUI（MewUI · Flutter · SwiftUI · Compose · egui 等）

适用于不依赖外部样式表（CSS/QSS）或 XML/XAML，而是**直接在编程语言中通过流式链式调用（Fluent Markup）或声明式函数构建 UI 树**的框架，典型代表包括 **MewUI (`Aprillz.MewUI`)**、**Flutter**、**SwiftUI**、**Jetpack Compose / Compose Multiplatform**、**.NET C# Markup**、**egui / GPUI** 等。

---

## 1. 核心陷阱与“代码优先”组件统一架构

在纯代码 UI 中，AI 最容易犯的致命错误是：**在每个业务页面里直接 `new Button()` / `TextField()` 并随手链式拼接 `.Padding(7).Height(30).FontSize(15)`，导致全应用到处是碎片魔法数值，同行高度与间距彻底失控！**

### 破局铁律：集中式 `Tokens / ThemeMetrics` + `App*` 工厂/封装组件
1. **全局主题先行**：在应用入口统一配置框架原生主题与尺寸度量，业务代码零裸写色值与随机像素。
2. **用轻量工厂 / 扩展方法 / 组合组件实现 `App*` 统一入口**：
   - 若项目已有 `AppButton`、`AppInput`、`AppUi.*` 封装，**100% 强制调用**，严禁在业务视图直接裸建未修饰的底层控件并手写零散尺寸。
   - 若为新项目（尤其是追求零反射与 NativeAOT 的轻量框架），建立一个零开销的静态工厂类或 Fluent 扩展方法（如 `AppUi.PrimaryButton(...)`、`AppUi.TextInput(...)`、`AppUi.Card(...)`），把字号、高度、内边距、圆角全部收口在一处。

---

## 2. MewUI (`Aprillz.MewUI`) 专项防坑指南

MewUI 专为 **.NET NativeAOT、裁剪友好（Trim-safe）、几 MB 独立单文件极速启动的小工具/桌面应用**而设计，编写 MewUI 代码时必须遵守其原生哲学：

1. **善用 `ThemeManager` 与 `ThemeMetrics` 全局锁死高度和圆角（严禁逐个控件乱设高度）**：
   - MewUI 内置 `ThemeManager`（管理 `ThemeVariant.System/Light/Dark`、`DefaultAccent`、`ThemeSeed` 及 **`ThemeMetrics`**）。
   - 通过 `ThemeManager.DefaultMetrics` 全局统一 `BaseControlHeight`（如 `32` 或 `36`）、`ControlCornerRadius`（如 `6`）与 `ItemPadding`，让全应用的 `Button`、`TextBox`、`ComboBox` 在底层 `Measure/Arrange` 阶段**天然拥有 100% 一致的同行高度与圆角**，切忌在业务代码里有的控件设高度、有的不设！
2. **优先使用容器 `.Spacing()` 与 4pt 栅格 `.Padding()`**：
   - `StackPanel` 与 `Grid` 原生支持流式 `.Spacing(...)` 与 `.Padding(...)`（如 `new StackPanel().Vertical().Spacing(8).Padding(16)`、`new Grid().Columns("Auto, *").Spacing(8)`）。
   - 统一从 `UiTokens` 常量（`4, 8, 12, 16, 24`）取值，**严禁在子控件上随手塞 `.Padding(5)`、`.Spacing(7)` 等随机数值**。
3. **用静态工厂 / C# 扩展方法构建 `App*` 封装（保持 100% NativeAOT 友好）**：
   - 严禁引入反射、动态代码生成或臃肿第三方依赖破坏 NativeAOT！
   - 推荐封装轻量静态构建器（如 `AppButton.Primary("保存", onClick)`、`AppCard.Wrap(content)` 或扩展方法 `.AsSectionTitle()`），统一管控主次按钮区分（每个窗口仅 1 个强调色主按钮）、字号阶梯（正文 `13/14`、小标题 `16`）与标准间距。
4. **窗口弹性缩放与极简微交互优雅降级**：
   - 表单行与工具栏使用 `new Grid().Columns("Auto, *, Auto").Spacing(8)` 或 `DockPanel`，确保窗口拉伸时输入框（`*`）自适应伸缩，两侧标签与按钮（`Auto`）绝不被挤压截断。
   - 遵循 MewUI 极简高帧率定位：依靠 `ThemeSeed` / `Accent` 提供清晰即时的 Hover / Pressed / Focused / Disabled 状态色与禁用防重入控制，**严禁手搓定时器循环改尺寸/颜色去做伪动画**。
   - 耗时文件/网络任务使用 C# `async/await` 配合按钮禁用态（文案/状态切换为处理中），严禁阻塞 UI 消息循环。

---

## 3. Flutter / SwiftUI / Jetpack Compose 专项要点

- **Flutter**：
  - 全局通过 `ThemeData`（`ColorScheme`、`InputDecorationTheme`、`FilledButtonThemeData`、`OutlinedButtonThemeData`）统一锁死 `minimumSize / fixedSize`（高度 `36` 或触控端 `44~48`）、`contentPadding` 与 `BorderRadius.circular(6)`，从根源消灭 `TextField` 与 `ElevatedButton` 并排高低不一的顽疾！
  - 间距统一封装 `SizedBox(width: 8)` / `Gap(8)` 常量，列表/长内容必配 `Expanded` / `Flexible` + `TextOverflow.ellipsis` 防止 `RenderFlex overflowed` 黄黑条崩溃。
- **SwiftUI / Jetpack Compose**：
  - 抽离统一的 `ViewModifier`（SwiftUI）或自定义 `AppButton / AppTextField` `@Composable` 函数（Compose），严禁在业务 Screen 里反复拼装几十行 `.padding().background().clipShape()`。
  - 同行 `HStack(alignment: .center, spacing: 8)` / `Row(verticalAlignment = Alignment.CenterVertically, horizontalArrangement = Arrangement.spacedBy(8.dp))` 显式声明对齐与 4pt 栅格间距；动画统一使用 `150ms` 轻量状态动画且在 `disabled` 时禁用缩放。

---

## 4. 机械检查项

检索本次新增/修改的业务视图代码：
- 是否绕过项目 `App*` 封装组件/工厂方法，在业务树中散写了大量硬编码颜色（`Color.FromRgb(...)` / `0xFF...`）和随机非 4pt 倍数的 `.Padding()` / `.Spacing()`？
- 同行 `TextBox/TextField`、`ComboBox/Dropdown` 与 `Button` 是否共享同一高度度量且垂直居中？
- 是否残留了 Emoji 充当 UI 图标？
