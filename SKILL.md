---
name: engineering-standards
description: "全栈软件工程、系统架构与 UI 设计统一规范路由入口。凡涉及系统架构设计、新项目搭建、功能开发、代码重构、模块拆分、API/数据库设计或任何前端与桌面/移动 UI 界面开发修改时必须激活，按任务维度与技术栈按需加载对应细则。"
---

# Engineering Standards 路由总表

> **按需加载协议**：本文件仅负责路由分发。动工编码、重构或输出架构方案前，必须根据当前任务的 **① 工程阶段**、**② 编程语言** 与 **③ UI 框架范式** 仅读取下方命中的参考文件（严禁跳过必读基线盲写代码，亦无需加载与当前技术栈无关的文档）。

---

## 一、核心工程与架构基线路由（跨语言通用）

| 触发场景 | 路由目标文件 | 加载要求 |
| :--- | :--- | :--- |
| 编写、修改或重构任何代码文件（管控文件规模、模块拆分与 AI 行为边界） | [code-organization-and-ai-constraints.md](./references/core/code-organization-and-ai-constraints.md) | **编码必读** |
| 新项目初始化、系统设计、新模块开发、跨层功能实现、引入扩展点或架构重构 | [system-architecture-and-maintainability.md](./references/core/system-architecture-and-maintainability.md) | **架构与跨层开发必读** |
| 设计或实现 API 接口、数据库交互、异常处理、异步并发、安全鉴权或测试 | [reliability-data-api-and-security.md](./references/core/reliability-data-api-and-security.md) | **涉及时必读** |

---

## 二、前后端编程语言路由（仅加载当前项目涉及的语言）

| 编程语言 / 数据层 | 适用范围 | 路由目标文件 |
| :--- | :--- | :--- |
| **TypeScript / JavaScript** | Web 前端、Node.js、Bun、Deno、全栈应用 | [typescript-javascript.md](./references/languages/typescript-javascript.md) |
| **C# / .NET** | ASP.NET Core 后端、桌面客户端、NativeAOT 工具 | [csharp-dotnet.md](./references/languages/csharp-dotnet.md) |
| **Python** | FastAPI / 后端服务、PySide6 桌面、自动化与数据工程 | [python.md](./references/languages/python.md) |
| **Go** | 微服务、高并发后端、云原生组件、CLI 工具 | [go.md](./references/languages/go.md) |
| **Rust** | 高性能服务端、系统级模块、CLI、Tauri 宿主后端 | [rust.md](./references/languages/rust.md) |
| **Java / Kotlin** | Spring Boot 企业后端、JVM 服务、Android / KMP | [java-kotlin.md](./references/languages/java-kotlin.md) |
| **C / C++** | 原生高性能模块、桌面底层、Qt C++、嵌入式系统 | [c-cpp.md](./references/languages/c-cpp.md) |
| **SQL / Database** | PostgreSQL、MySQL、SQLite 表结构、索引、ORM 与迁移 | [sql-database.md](./references/languages/sql-database.md) |

---

## 三、UI 界面与设计系统路由（仅当任务涉及界面、组件或样式时加载）

凡涉及编写、修改或审查任何 UI 界面时，**必须先读取 UI 核心总纲** [design-system-core.md](./references/ui/design-system-core.md)，**并同时按项目 UI 框架范式加载以下匹配的 1 份落地细则**：

| UI 编程范式 | 覆盖框架与技术栈 | 路由目标文件 |
| :--- | :--- | :--- |
| **Web 与混合桌面宿主** | HTML/CSS、Vue/React/Svelte、Tailwind、WebView2、Tauri、Electron | [web-and-hybrid.md](./references/ui/web-and-hybrid.md) |
| **代码优先流式 / 声明式 GUI** | MewUI (`Aprillz.MewUI`)、Flutter、SwiftUI、Jetpack Compose、egui、Slint | [code-first-declarative.md](./references/ui/code-first-declarative.md) |
| **XAML / XML 声明式模板桌面** | WPF、Avalonia UI、WinUI 3、.NET MAUI | [xaml-markup-desktop.md](./references/ui/xaml-markup-desktop.md) |
| **面向对象命令式控件树** | PySide6 / PyQt6、Qt Widgets、WinForms、wxWidgets、GTK | [imperative-widget-toolkits.md](./references/ui/imperative-widget-toolkits.md) |

---

## 四、未列举技术栈回退路由

- 若项目使用的语言或框架未在第二、三节单独列出（如 PHP、Ruby、Zig、Dart 服务端等），必须加载 **第一节核心工程基线**（若含界面则同步加载 [design-system-core.md](./references/ui/design-system-core.md)），并将职责拆分、文件规模红线、单向依赖与结构化错误处理映射至该技术栈的官方惯用法（Idiomatic Style）。
