# Go 工程与编码规范

适用于高并发后端服务、微服务、云原生基础设施与 CLI 工具。

---

## 1. 地道包设计（Idiomatic Package Layout）

- **按职责建内聚小包，封杀垃圾包名**：包名采用简短、小写、单数且自解释的业务名词（如 `order`、`auth`、`ratelimit`）；**严禁创建 `util`、`common`、`misc`、`base`、`types` 等语义模糊的大杂烩包**。
- **包内按子关注点多文件组织**：同一 package 内利用同包可见性按职责拆分为多个专注的 `.go` 文件（如 `service.go`、`repository.go`、`errors.go`、`service_test.go`），严禁将整个包所有逻辑堆进单一巨型文件。
- **接口按需小巧定义（Accept Interfaces, Return Structs）**：接口保持极小（通常 1~3 个方法）；单一模块解耦优先在**消费方**所在包按需定义最小接口（若某一核心契约如 `TxManager`、领域 `Repository` 被多包共同消费，则集中定义在核心领域层包内以避免多处重复抄写）；**严禁照搬 Java 习惯在实现方预先为每个 Struct 机械配一个十几个方法的巨型接口**。

---

## 2. 显式错误处理铁律

- **零忽略错误**：**严禁使用 `_` 丢弃可能失败的 `error` 返回值**（极少数明确无需处理的最佳努力清理操作必须写注释说明原因）。
- **包装上下文而非重复打日志**：向上返回错误时使用 `fmt.Errorf("load user %s: %w", userID, err)` 附加业务上下文并保留错误链；上层统一用 `errors.Is` / `errors.As` 判断哨兵错误或自定义错误类型，严禁靠字符串包含（`strings.Contains(err.Error(), ...)`）匹配错误。
- **禁用业务 `panic`**：`panic` 仅限程序启动阶段不可恢复的致命环境配置损坏；**常规请求处理与业务代码中绝对禁止主动 `panic`**，且顶层 HTTP/RPC Server 与后台 Goroutine 入口必须配备 `recover()` 中间件防单请求搞崩整进程。

---

## 3. 并发、Goroutine 生命周期与 `context.Context`

- **每个 Goroutine 必须有明确的退出路径**：**严禁射后不理地裸写 `go func() { ... }()`**！启动任何后台协程前，必须设计好它何时退出、通过哪个 `ctx.Done()` 或 `close(ch)` 停止，并用 `sync.WaitGroup` 或 `errgroup.WithContext` 等待优雅收敛，彻底杜绝 Goroutine 与内存泄漏。
- **`context.Context` 首参贯穿**：所有涉及网络、数据库、锁等待与跨服务调用的函数，第一个参数必须为 `ctx context.Context`（严禁把 `Context` 存进 Struct 字段里！），外部调用必须附加 `context.WithTimeout`。
- **并发数据安全**：
  - 原生 `map` 并发读写会直接触发不可 `recover` 的运行时 Fatal 崩溃！共享状态必须用 `sync.RWMutex` 保护或通过 Channel 串行所有权。
  - 含 `sync.Mutex / sync.WaitGroup / atomic` 的结构体必须传指针，**严禁按值拷贝**（务必通过 `go vet` 检查）。
  - `http.Client` 必须显式配置 `Timeout`（禁止使用无超时的 `http.DefaultClient`），且只有在 `err == nil` 后才紧跟 `defer resp.Body.Close()`；从超大 `[]byte` 缓冲区截取极小子切片长期保存前必须 `bytes.Clone` 拷贝，防止整个底层大数组被钉死在内存中无法 GC。
