# C / C++ 工程与编码规范

适用于现代 C++（C++17 / C++20 / C++23）原生桌面应用、高性能计算模块、Qt C++ 与纯 C 系统/嵌入式工程。

---

## 1. 文件拆分与头文件编译隔离

- **头文件极简与零全局污染**：
  - 头文件（`.h / .hpp`）必加 `#pragma once` 或标准 Include Guard；**绝对禁止在头文件全局作用域写 `using namespace std;`（或任何 `using namespace`）**！
  - 头文件内能用**前向声明（Forward Declaration）**解决的指针/引用依赖，绝不 `#include` 重型头文件；实现细节全部下沉至 `.cpp` 源文件。

---

## 2. RAII 资源生命周期与内存安全（第一生命线）

- **现代 C++ 业务层零裸 `new / delete`**：
  - 所有动态内存、文件句柄、Socket、锁与系统句柄 **100% 绑定 RAII 对象管理**！独占所有权默认首选 `std::unique_ptr`（`std::make_unique`），仅当存在确凿的多方并发共享生命周期时才使用 `std::shared_ptr`（并警惕循环引用，反向观察指针用 `std::weak_ptr`）。
  - 非拥有型只读传参优先使用轻量视图 `std::string_view`、`std::span<const T>` 或 `const T&`，避免无谓深拷贝。
  - **框架对象树与智能指针防冲突（Qt C++ 致命陷阱）**：在 Qt C++ 等自带父子对象树析构机制的框架中，**凡指定了 `parent` 的 `QObject / QWidget` 生命周期归父对象树自动托管（外部观察使用安全弱指针 `QPointer<T>`），绝对禁止对有 `parent` 的 `QObject` 同时套 `std::unique_ptr` / `std::shared_ptr`**，否则窗口销毁时必触发 Double Free 崩溃！
- **纯 C 代码对称清理铁律**：
  - 每次 `malloc / calloc / realloc` 与系统资源申请后**必须立即判空（`NULL` 检查）**；多步资源申请的函数统一采用 **`goto cleanup;` 单一退出清理路径**按逆序安全释放已申请资源，杜绝中间分支 `return` 造成内存与句柄泄漏。

---

## 3. 封杀未定义行为（Undefined Behavior）与并发陷阱

- **悬垂引用（Dangling Reference）头号重灾区**：
  - **严禁在异步回调、线程或延迟执行的 Lambda 中使用默认按引用捕获 `[&]`**（局部变量销毁后回调触发即直接内存崩溃）！跨生命周期异步闭包必须显式按值/移动捕获所需数据或配合 `weak_ptr` 判活。
  - 函数绝不返回指向局部栈对象的指针或 `std::string_view / std::span`。
- **类型与边界安全**：
  - 禁用 C 风格暴力强转 `(Type*)ptr`，显式使用 `static_cast`；跨线程共享标志位必须使用 `std::atomic<T>` 或 `std::mutex` + `std::scoped_lock`（**严禁拿 `volatile` 当多线程同步原语**！）。
  - 容器遍历期间若发生删除/扩容需严格处理迭代器失效（优先使用 `std::erase_if` 算法）。
- **高标准编译告警**：保持 `-Wall -Wextra -Wpedantic`（MSVC `/W4`）零新增警告，严禁用强转掩盖有符号/无符号比较或窄化截断隐患。
