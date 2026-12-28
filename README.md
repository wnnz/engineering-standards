# Engineering Standards (`engineering-standards`)

面向 AI Coding Agents（Antigravity、Claude Code、Codex、Cursor 等）的**模块化全栈软件工程、系统架构与跨平台 UI 设计系统规范**。

采用**纯路由主文件（Pure-Routing `SKILL.md`）+ 渐进式按需加载（Progressive Disclosure）**架构：主文件仅占极少上下文 Token，Agent 会根据当前任务的工程阶段、编程语言与 UI 框架精准读取匹配的细则文件。

---

## 核心解决的问题

1. **杜绝巨型“上帝文件”与面条代码**：严格量化单文件/单函数行数上限，强制高内聚职责拆分，禁止往超长历史文件中继续堆砌逻辑。
2. **保证架构清晰与长期可维护性**：强制单向分层依赖、零循环依赖、配置强类型收口、防腐层隔离与恰当的复杂度控制（反过度设计亦反无架构裸奔）。
3. **跨前后端主流语言惯用法约束**：内置 TypeScript/JS、C#/.NET、Python、Go、Rust、Java/Kotlin、C/C++ 与 SQL 数据库的高频防坑细则。
4. **消除“AI 味”粗糙界面**：覆盖 Web、WebView2/Tauri/Electron、MewUI/Flutter/SwiftUI/Compose、WPF/Avalonia 与 PySide6/Qt，强制复用 `App*` 等基础封装组件，锁死同行像素级等高、4pt 间距栅格、克制色盘（零廉价渐变）、圆角层级与微动效。

---

## 目录结构

```text
engineering-standards/
├── SKILL.md                                           # 纯路由入口（仅含触发与分发规则）
├── AGENTS.md                                          # 常驻强制触发红线（可直接放入任何业务项目根目录）
└── references/
    ├── core/                                          # 跨语言工程与架构基线
    │   ├── code-organization-and-ai-constraints.md    # 代码拆分、文件规模上限与 AI 编码红线
    │   ├── system-architecture-and-maintainability.md # 分层架构、依赖方向、解耦与可维护性
    │   └── reliability-data-api-and-security.md       # 错误处理、API 契约、并发安全与可测试性
    ├── languages/                                     # 前后端主流语言规范
    │   ├── typescript-javascript.md
    │   ├── csharp-dotnet.md
    │   ├── python.md
    │   ├── go.md
    │   ├── rust.md
    │   ├── java-kotlin.md
    │   ├── c-cpp.md
    │   └── sql-database.md
    └── ui/                                            # 跨平台 UI 设计系统
        ├── design-system-core.md                      # UI 场景密度矩阵、纯拼装公理与 12 条通用设计铁律
        ├── web-and-hybrid.md                          # Web / WebView2 / Tauri / Electron
        ├── code-first-declarative.md                  # MewUI / Flutter / SwiftUI / Compose / egui
        ├── xaml-markup-desktop.md                     # WPF / Avalonia / WinUI 3 / MAUI
        └── imperative-widget-toolkits.md              # PySide6 / Qt Widgets / WinForms
```

---

## 安装与使用

### 1. 全局安装（推荐）

**Antigravity 全局目录：**
```bash
git clone https://github.com/wnnz/engineering-standards.git ~/.gemini/config/skills/engineering-standards
```

**通用 `.agents` 全局目录（兼容 Codex / Claude Code 等）：**
```bash
git clone https://github.com/wnnz/engineering-standards.git ~/.agents/skills/engineering-standards
```

**或通过 `skills` CLI 安装：**
```bash
npx skills add wnnz/engineering-standards
```

### 2. 配置常驻 `AGENTS.md`（防止 AI 跳过 Skill）

由于 Skill 采用按需渐进式加载，仓库根目录直接提供了即插即用的 [`AGENTS.md`](./AGENTS.md)，确保 Agent 在做微小改动时也 **100% 触发并遵守本规范**：

- **放入业务项目（最简方式）**：直接将根目录的 `AGENTS.md` 复制到你的项目根目录（若项目已有 `AGENTS.md`，将文件内容追加进去即可）。
- **本机全局常驻**：
  - **Antigravity**：放入 `~/.gemini/config/plugins/engineering-standards-guard/rules/AGENTS.md`（配合同目录 `plugin.json` 全局自动加载）。
  - **Codex / Claude Code**：将 `AGENTS.md` 内容追加至 `~/.codex/AGENTS.md` 与 `~/.claude/CLAUDE.md`。
