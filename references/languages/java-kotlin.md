# Java / Kotlin 工程与编码规范

适用于 Spring Boot / JVM 企业级后端服务、高可用中间件及 Android / Kotlin Multiplatform 应用。

---

## 1. 模块职责拆分与依赖注入规范

- **按用例拆分 Service 与免除空壳接口套娃**：严禁写出包揽一切的全能 `XxxServiceImpl` / `XxxManager`！按独立业务用例或高内聚子领域拆分服务类；无多态与跨模块防腐需求的内部应用服务直接定义为具体类，无需机械套一层 `IXxxService + XxxServiceImpl` 一对一空转发接口。
- **严禁跨层裸查与直接暴露持久化 Entity**：Controller 层仅做参数校验与协议适配，严禁直接注入 `Mapper / JpaRepository`；**严禁将 JPA/ORM `@Entity` 实体直接作为 HTTP 响应返回或直接接收外部入参**（会导致内部敏感字段泄漏及 Jackson 懒加载序列化崩溃），必须显式映射为干净的 Request/Response `record / data class`。
- **强制构造器注入**：
  - **严禁使用 `@Autowired` / `@Resource` 字段注入**！一律使用**构造器注入 + `private final`（Kotlin `private val`）不可变依赖字段**，既能在启动与单测时保证依赖非空，又能第一时间暴露循环依赖并迫使开发者及时拆解过胖的类（当构造器参数超过 5~6 个时，说明该类职责过载，必须拆分！）。

---

## 2. 现代 Java (17/21+) 与 Kotlin 语言惯用法

- **不可变数据载体与精确类型**：
  - Java 优先使用 `record` 表达 DTO、Query 参数、事件与不可变值对象；Kotlin 使用 `data class` 与 `sealed interface / sealed class` 穷尽建模状态与结果。
  - **`BigDecimal` 精确构造与比较陷阱**：构造 `BigDecimal` 必须使用字符串构造器 `new BigDecimal("0.10")` 或 `BigDecimal.valueOf(...)`（**严禁 `new BigDecimal(0.1)` 引入二进制浮点误差**），除法必显式传入精度与 `RoundingMode`，数值大小判等使用 `compareTo(...) == 0` 而非区分精度的 `.equals()`。
- **空安全铁律**：
  - **Java**：方法可能查无结果时返回 `Optional<T>`（集合为空一律返回 `List.of()` 空集合，**严禁返回 `null` 集合**；`Optional` 严禁用于类字段或方法入参）；对象判等使用常量在前或 `Objects.equals(a, b)`。
  - **Kotlin**：充分利用编译器空安全（`?.`、`?:`），**业务代码中严禁使用 `!!` 强制非空操作符**！

---

## 3. 数据库事务、并发与协程安全

- **最小化 `@Transactional` 事务边界（防连接池雪崩）**：
  - **严禁在大方法上无脑贴 `@Transactional` 后在事务内发起远程 HTTP/RPC 调用、发消息队列或做慢速文件 I/O**！外部远程调用必须移出数据库事务之外，仅在纯数据库落盘的极短临界区开启事务，并注意同类内部自调用（`this.method()`）会导致 Spring AOP 事务失效的陷阱。
  - 声明 `@Transactional(rollbackFor = Exception.class)` 确保受检异常同样正确回滚。
- **线程与 Kotlin 结构化并发**：
  - Java 线程池必须使用有界队列与明确命名工厂（或 Java 21 Virtual Threads 处理高并发阻塞 I/O，同时用 Semaphore 限制下游资源并发度），严禁用无界 `Executors.newFixedThreadPool / newCachedThreadPool` 导致 OOM。
  - Kotlin 协程**严禁使用 `GlobalScope.launch`**，必须绑定明确的生命周期 `CoroutineScope`；阻塞 I/O 切至 `withContext(Dispatchers.IO)`；捕获全量 `Exception` 时**必须先重抛 `if (e is CancellationException) throw e`**，防止破坏协程取消传播。
