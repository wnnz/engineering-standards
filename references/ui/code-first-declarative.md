# 范式 B：代码优先流式 / 声明式 GUI（MewUI · Flutter · SwiftUI · Compose · egui 等）

适用于不依赖外部样式表（CSS/QSS）或 XML/XAML，而是**直接在编程语言中通过流式链式调用（Fluent Markup）或声明式函数构建 UI 树**的框架，典型代表包括 **MewUI (`Aprillz.MewUI`)**、**Flutter**、**SwiftUI**、**Jetpack Compose / Compose Multiplatform**、**.NET C# Markup**、**egui / GPUI** 等。

---

## 1. 核心陷阱与“代码优先”组件统一架构

在纯代码 UI 中，AI 最容易犯的致命错误是：**在每个业务页面里直接 `new Button()` / `TextField()` 并随手链式拼接 `.Padding(7).Height(30).FontSize(15)`，导致全应用到处是碎片魔法数值，同行高度与间距彻底失控！**

### 破局铁律：集中式 `Tokens / ThemeMetrics` + 视图纯布局拼装公理
1. **全局主题先行**：在应用入口统一配置框架原生主题与尺寸度量，业务代码零裸写色值与随机像素。
2. **按“结构特征”封闭封装（绝不靠组件名单穷举）**：
   - **业务视图纯拼装边界**：业务窗口/页面构建代码中，只允许出现纯布局排列面板（`StackPanel / Grid / DockPanel / Row / Column`）与已封装组件的组合调用。
   - **一票否决判定**：凡在业务视图内直接对底层图元链式附加视觉外壳装饰（背景色、边框、圆角、内边距样板）或独立状态交互逻辑来拼凑某个 UI 单元——**不论它叫什么控件名**，只要无特定业务数据耦合，一律提炼入（或复用）全局 `App*` 基础组件/静态 Fluent 工厂层（NativeAOT 项目保持零反射静态方法/扩展方法）；若含业务领域语义且跨处复用（`>= 2` 处）则提炼为共享业务组件；单窗口超长局部块拆为私有子视图构建单元。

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
4. **有界分栏局部滚动与极简微交互优雅降级**：
   - **防止单列高内容撑爆整窗**：多栏并列（如左树/配置 + 右列表/日志）或主从工作区必须使用 `new Grid().Rows("Auto, *").Columns("260, *")` 或 `DockPanel` 锁定 `*` 剩余视口高度，将长列表/日志/表格单独置于所属格的滚动容器内独立滚动，**严禁把整窗所有并列面板塞进同一个外层全局滚动容器，亦严禁把可滚动列表直接放进无高度上界的垂直 `StackPanel` 中**！
   - 表单行与工具栏使用 `new Grid().Columns("Auto, *, Auto").Spacing(8)` 确保窗口拉伸时输入区（`*`）伸缩、两侧控件（`Auto`）不被挤扁。
   - 遵循 MewUI 极简高帧率定位：依靠 `ThemeSeed` / `Accent` 提供清晰即时的 Hover / Pressed / Focused / Disabled 状态色与禁用防重入控制，**严禁手搓定时器循环改尺寸/颜色去做伪动画**；耗时任务使用 `async/await` 避免阻塞 UI 消息循环。

---

## 3. Flutter / SwiftUI / Jetpack Compose 专项要点

- **Flutter**：
  - 全局通过 `ThemeData` 统一锁定所有单行交互组件的 `minimumSize / fixedSize` 高度、`contentPadding` 与圆角 Token，从根源消除同行输入与动作控件高低不一的问题。
  - 间距统一通过常量 `Gap` / `SizedBox` 引用 4pt 栅格；同行或分栏内含长列表时，必须在有界父高度下为该列单独包裹 `Expanded / Flexible` + 独立 `ListView / CustomScrollView` 局部滚动（严禁在外层无脑套全屏 `SingleChildScrollView` 把并列短面板一并滚走，亦严禁在无限高 `Column` 内裸放 `ListView` 触发崩溃）。
- **SwiftUI / Jetpack Compose**：
  - 凡具备独立视觉外壳或交互状态的通用 UI 单元，一律抽离为统一的 `ViewModifier` / 自定义 `View`（SwiftUI）或 `App*` `@Composable` 组件（Compose），严禁在业务 Screen 内反复链式堆叠 `.padding().background().clipShape()`。
  - 同行 `HStack(alignment: .center, spacing: ...)` / `Row(verticalAlignment = Alignment.CenterVertically, horizontalArrangement = Arrangement.spacedBy(...))` 显式声明居中对齐与栅格间距。

---

## 4. 机械检查项

检索本次新增/修改的业务视图构建代码：
- 业务视图树中是否仅包含纯布局面板与已封装组件/工厂调用，零散落的裸颜色字面量（`Color.FromRgb` / `0xFF...`）与非栅格 `.Padding() / .Spacing()`？
- 同一水平行内的所有单行交互控件是否共享同一全局高度度量且垂直居中？
