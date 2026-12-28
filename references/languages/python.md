# Python 工程与编码规范

适用于 FastAPI / 后端服务、PySide6 桌面应用、CLI 工具、数据处理与自动化工程（面向 Python 3.10+）。

---

## 1. 包模块化拆分与导入纪律

- **拒绝千行脚本**：单 `.py` 模块严格控制在 `<= 300 ~ 400` 行；按领域职责拆分子包，保持 `__init__.py` 极简（仅用于显式重导出公开 API `__all__`，**严禁在模块顶层或 `__init__.py` 执行网络连接、文件读写等导入期重副作用**）。
- **防循环导入**：利用清晰的分层方向消除循环依赖；仅属于静态类型注解的跨模块双向引用可置于 `if TYPE_CHECKING:` 块内。

---

## 2. 全面强类型注解与结构化建模

- **100% 函数签名类型标注**：所有公开与内部函数的参数及返回值必须写明现代类型注解（使用原生泛型 `list[str]`、`dict[str, int]`、`User | None`，无需旧式 `Optional/List`）。
- **消灭无结构裸 `dict` 漫游**：跨函数传递业务数据时，**严禁到处裸传无 Schema 的 `dict[str, Any]`**！外部边界输入与配置使用 `Pydantic BaseModel`（如 `pydantic-settings`），内部轻量数据载体使用 `@dataclass(slots=True, frozen=True)` 或 `TypedDict` / `Enum`。

---

## 3. Python 高频陷阱封杀

- **严禁可变默认参数**：绝对禁止写 `def add(item: str, bucket: list[str] = [])`！一律改用 `bucket: list[str] | None = None` 并在函数体内初始化，或 dataclass 使用 `field(default_factory=list)`。
- **精确异常处理与异常链**：
  - **严禁裸 `except:` 或吞掉所有异常的 `except Exception: pass`**（这会把 `KeyboardInterrupt`、拼写错误 `NameError` 等致命 Bug 一并悄无声息吞没）。
  - 捕获具体异常类型；包装并转换领域异常时**必须使用 `raise DomainError("...") from err`** 保留原始 Traceback。
- **现代标准库习惯**：文件路径一律使用 `pathlib.Path`（告别零散 `os.path.join` 字符串拼接）；文件、锁、网络连接与临时目录 100% 使用 `with` / `async with` 上下文管理器；文本文件读写显式声明 `encoding="utf-8"`（杜绝 Windows 默认 GBK 乱码崩溃！）。

---

## 4. 异步（`asyncio`）与并发安全

- **严禁在 `async def` 中混入同步阻塞调用（头号性能杀手）**：
  - 在 FastAPI / `asyncio` 协程内，**绝对禁止直接调用** `requests.*`、`time.sleep()`、同步数据库驱动或重度 CPU 计算（会卡死整个 Event Loop 所有并发请求）！
  - 异步 HTTP 改用复用连接池的 `httpx.AsyncClient` / `aiohttp`；无法异步化的阻塞库或耗时文件操作必须包裹 `await asyncio.to_thread(...)`（CPU 密集任务放入 `ProcessPoolExecutor`）。
- **桌面 GUI 主线程隔离**：在 PySide6 / Tkinter 等桌面程序中，长耗时任务必须放入后台线程并通过线程安全信号/队列回传 UI 线程更新界面。
