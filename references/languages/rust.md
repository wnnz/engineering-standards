# Rust 工程与编码规范

适用于高性能后端服务、系统组件、CLI 工具、WASM 模块与 Tauri 桌面宿主后端。

---

## 1. 模块拆分与类型驱动架构

- **极薄入口与子模块拆分**：`main.rs` 仅做配置加载、日志初始化与启动引导；拒绝将全部业务逻辑与命令处理器堆进单一 `lib.rs` 或 Tauri `commands.rs`，按业务子域拆分为独立子模块（推荐现代 `foo.rs` + `foo/bar.rs` 目录风格，无需旧式 `mod.rs`）。
- **让非法状态无法在编译期表示**：善用代数数据类型 `enum` 建模互斥业务状态，使用 **Newtype 模式**（如 `pub struct OrderId(Uuid);`）区分同底层的不同业务 ID，避免传错顺序。
- **借用优先，拒绝无脑 `.clone()` 摆平借用检查器**：函数只读入参优先接收切片引用 `&str`、`&[T]`、`&Path`（而非 `&String`、`&Vec<T>`、`&PathBuf`）；仅在跨线程转移所有权、异步 `'static` 任务或确实需要独立副本时才显式 `.clone()`（高共享只读大对象用 `Arc<T>`）。

---

## 2. 生产级错误处理（零 `unwrap` 恐慌）

- **生产路径封杀 `.unwrap()` 与 `.expect()`**：
  - 在非测试的业务、网络解析、文件读写与 Tauri Command 代码中，**绝对禁止调用 `.unwrap()`、`expect()` 或 `panic!()` / `unreachable!()` 处理运行时外部输入**（仅编译期可静态证明绝不可能失败的常量正则/字面量初始化可用 `.expect("静态不变量说明")`）。
  - 一律使用 `Result<T, E>` / `Option<T>` 配合 `?`、`let ... else { return ... }` 或模式匹配优雅恢复。
- **库与应用错误分层**：
  - 可复用核心库/领域层使用 `thiserror` 定义结构化精确错误枚举，方便调用方按变体分支处理；
  - 顶层应用/CLI 编排层可使用 `anyhow::Result` 并通过 `.with_context(|| format!(...))` 补充丰富故障现场；跨 FFI / Tauri IPC 返回给前端的错误必须实现干净可序列化的结构化错误 DTO。

---

## 3. 异步运行时（Tokio）与 `unsafe` 铁律

- **严禁阻塞异步工作线程**：在 `async fn` 中**严禁**调用 `std::fs`、`std::thread::sleep`、同步网络库或耗时 `> 1ms` 的同步计算/压缩加密，否则会饿死 Tokio 调度器；阻塞操作必须放入 `tokio::task::spawn_blocking`。
- **锁与 `.await` 边界**：在无 `.await` 的短临界区内优先使用标准库 `std::sync::Mutex / RwLock`（若项目已引入 `parking_lot` 则沿用，勿为此擅自新增依赖），并通过显式块作用域 `{ let guard = ...; } // drop before await` 确保**绝不持同步锁跨越 `.await` 点**；确需跨 `.await` 持锁时才改用 `tokio::sync::Mutex`。
- **极度克制 `unsafe`**：除非编写底层 FFI 绑定或经基准测试证明必需的极致底层结构，**业务代码一律禁止 `unsafe`**；任何合法的 `unsafe` 块上方必须写明 `// SAFETY:` 注释严格论证内存安全不变量。
- **交付检查**：代码必须通过 `cargo check` / `cargo clippy` 且不留未处理的编译器警告。
