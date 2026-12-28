# C# / .NET 工程与编码规范

适用于 ASP.NET Core 后端服务、桌面客户端（WPF / Avalonia / MewUI / WinUI）、CLI 工具与 NativeAOT 应用。

---

## 1. 项目组织与代码拆分

- **清晰命名空间与合理文件粒度**：常规公开类/接口坚持**单核心类型单 `.cs` 文件**并使用文件级命名空间（`namespace MyApp.Orders;`）；*合理豁免：同一代数数据类型（Discriminated Union 风格）派生的紧耦合子 `record` 变体，或同一简单命令配对的极短 `XxxRequest / XxxResponse` Record 允许内聚在同一文件中，避免产生大量 5 行微文件*。
- **极薄接入层与零业务 Code-Behind**：ASP.NET Controller / Minimal API Endpoint 仅负责路由绑定与响应映射，业务编排下沉至独立 Handler / Application Service；桌面应用的 `Window.xaml.cs`（Code-Behind）严禁塞入业务与网络请求代码，统一归入 ViewModel 与领域服务。

---

## 2. 现代 C# 类型安全与惯用法

- **全面启用可空引用类型（`<Nullable>enable</Nullable>`）**：显式区分 `T` 与 `T?`；**严禁滥用容忍运算符 `null!` / `default!` 掩盖潜在空引用**（EF Core 实体私有无参构造或必由框架注入的属性除外）。
- **不可变数据建模与合理 `sealed`**：DTO、事件消息、配置快照与领域值对象优先使用 `sealed record` 或 `readonly record struct`；无继承扩展意图的叶子服务实现类（尤其通过接口注册 DI 或面向 NativeAOT 的内部类）优先标记 `sealed`（需支持 ORM 动态代理、测试框架虚方法拦截或 UI 自定义控件派生的基类除外）。
- **高频性能习惯**：集合判空优先 `list.Count == 0` 或 `Any()`（避免对已知 `ICollection` 走 LINQ 枚举器开销）；循环内字符串拼接用 `StringBuilder`；只读切片解析优先 `ReadOnlySpan<char> / ReadOnlyMemory<byte>`。

---

## 3. 异步编程铁律（封杀死锁与线程池饥饿）

- **严禁同步阻塞异步（Sync-over-Async）**：**绝对禁止**在业务代码（尤其是 UI 主线程与 ASP.NET 请求线程）中调用 `.Result`、`.Wait()` 或 `.GetAwaiter().GetResult()`！必须全链路 `async / await` 异步到底。
- **严禁 `async void`**：除框架强制签名的顶层 UI 事件处理器（如 `Button_Click`）外，**所有异步方法必须返回 `Task` / `Task<T>` / `ValueTask<T>`**；且顶层 `async void` 事件处理器最外层**必须包裹 `try-catch`** 防止未捕获异常直接闪退整个进程。
- **贯穿传递 `CancellationToken`**：所有涉及网络、数据库、文件流与延时的异步方法必须在签名末尾接收 `CancellationToken cancellationToken = default` 并一路向下透传。

---

## 4. 资源管理、依赖注入与 NativeAOT 注意事项

- **确定性释放**：一切实现 `IDisposable` / `IAsyncDisposable` 的对象（`Stream`、`DbContext`、`SemaphoreSlim`、数据库事务、图像画笔句柄）必须使用 `using var` / `await using var` 或明确由 DI 容器托管释放。
- **DI 生命周期红线**：**严禁将 `Scoped` 服务（如 EF Core `DbContext`）直接注入到 `Singleton` 服务或后台常驻 `BackgroundService` 构造函数中**（需注入 `IServiceScopeFactory` 按次创建 Scope）；**严禁每次请求 `new HttpClient()`**（必须通过 `IHttpClientFactory` 或复用长生命周期 `SocketsHttpHandler` 防止 Socket 端口耗尽）。
- **NativeAOT / Trim 兼容（如 MewUI 与轻量单文件工具）**：开启 `<PublishAot>true</PublishAot>` 的项目严禁使用未标注的运行时反射与动态 `JsonSerializer.Serialize(obj)`，必须配合 C# Source Generators（如 `[JsonSerializable]` 源生成上下文）。
