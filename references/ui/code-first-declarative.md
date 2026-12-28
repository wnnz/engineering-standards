# 范式 B：代码优先流式 / 声明式 GUI（MewUI · Flutter · SwiftUI · Compose · egui 等）

## 1. 纯代码 UI 的封装落地（杜绝链式魔法值散落）

- **集中式 `ThemeMetrics / ThemeData` + 轻量 `App*` 封装入口**：在应用入口统一配置框架主题与控件基础高度/圆角度量；业务视图树只允许拼装纯布局面板（`StackPanel / Grid / DockPanel / Row / Column`）与已封装组件——凡需对底层图元链式附加背景/边框/圆角/内边距或状态交互的 UI 单元，一律按总纲三级法则收口至 `App*` 封装组件或零反射静态 Fluent 工厂/扩展方法（如 `AppButton.Primary(...)`、`ViewModifier`、`@Composable`）。

---

## 2. MewUI (`Aprillz.MewUI`) 专项防坑指南

MewUI 专为 **.NET NativeAOT、裁剪友好（Trim-safe）、几 MB 独立单文件极速启动的小工具/桌面应用**而设计，编写 MewUI 代码时必须遵守其原生哲学：

1. **善用 `ThemeManager` 与 `ThemeMetrics` 全局锁死高度和圆角（严禁逐个控件乱设高度）**：
   - MewUI 内置 `ThemeManager`（管理 `ThemeVariant.System/Light/Dark`、`DefaultAccent`、`ThemeSeed` 及 **`ThemeMetrics`**）。
   - 通过 `ThemeManager.DefaultMetrics` 全局统一 `BaseControlHeight`（如 `32` 或 `36`）、`ControlCornerRadius`（如 `6`）与 `ItemPadding`，让全应用的 `Button`、`TextBox`、`ComboBox` 在底层 `Measure/Arrange` 阶段**天然拥有 100% 一致的同行高度与圆角**，切忌在业务代码里有的控件设高度、有的不设！
2. **优先使用容器 `.Spacing()` 与 4pt 栅格 `.Padding()`**：
   - `StackPanel` 与 `Grid` 原生支持流式 `.Spacing(...)` 与 `.Padding(...)`（如 `new StackPanel().Vertical().Spacing(8).Padding(16)`、`new Grid().Columns("Auto, *").Spacing(8)`）。
   - 统一从 `UiTokens` 常量（`4, 8, 12, 16, 24`）取值，**严禁在子控件上随手塞 `.Padding(5)`、`.Spacing(7)` 等随机数值**。
3. **零反射 `App*` 封装（100% NativeAOT & Trim 友好）**：严禁引入运行时反射或重型第三方依赖，统一使用静态工厂方法或 C# 扩展方法封装 `App*` 控件与容器变体。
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
