# TypeScript / JavaScript 工程与编码规范

适用于 Web 前端（Vue / React / Svelte 等）、Node.js / Bun / Deno 服务端及全栈项目。

---

## 1. 模块拆分与目录组织

- **视图、状态与纯转换逻辑分离**：复杂前端组件必须将**异步请求与状态机提取为独立 Hook / Composable（`useXxx.ts`）**，将纯数据计算与格式转换提取为无框架依赖的纯函数模块，保持视图模板专注声明式布局拼装。
- **共享类型单一来源（SSOT）**：跨文件共享的领域模型与 API DTO 类型必须在领域类型文件或 Schema 定义处集中声明导出（如 `type User = z.infer<typeof UserSchema>`），**严禁在多个页面/Service 文件中各自重复手抄同构 `interface`**。
- **谨慎使用 `index.ts` 桶文件（Barrel Files）**：仅在独立子包或特性模块的**最外层公开边界**按需提供薄入口 `index.ts`；**严禁在模块内部多层目录套娃 `export * from ...`**（极易引发隐式循环依赖、破坏打包 Tree-shaking 并拖慢测试启动）。
- **命名导出优先**：优先使用具名导出（`export function / export interface`）保持全仓重命名与搜索一致性（框架路由约定必须 `export default` 的页面文件除外）。

---

## 2. 严格类型系统（零 `any` 逃逸）

- **封杀裸 `any` 与暴力断言**：
  - 严禁写 `any`、`@ts-ignore`、`@ts-nocheck`！对不可信外部数据（API 响应、`JSON.parse`、`catch (err)`）一律使用 `unknown` 并通过 Schema 校验库（如 Zod / Valibot）或类型守卫函数（Type Guards）收窄类型。
  - 严禁滥用非空断言 `obj!.prop` 和双重强转 `as unknown as T` 欺骗编译器；优先用可辨识联合类型（Discriminated Unions，`type State = { status: 'loading' } | { status: 'ready'; data: T }`）消除不可能状态。
- **优先推导与只读约束**：常量配置使用 `as const` 或 `satisfies` 保留字面量精确类型且兼顾契约校验；入参集合若不修改，优先声明为 `readonly T[]` / `Readonly<T>`。

---

## 3. 异步、并发与副作用安全

- **零悬浮 Promise（No Floating Promises）**：所有返回的 `Promise` 必须被 `await`、`return` 或显式挂载 `.catch(...)`；事件回调中触发异步逻辑必须内部闭环捕获异常。
- **最大化无依赖并发**：多个互不依赖的异步 I/O 严禁写成串行 `await a(); await b();` 或在 `for` 循环中逐个无脑串行等待，应使用 `Promise.all([...])` 或 `Promise.allSettled([...])`（批量高并发需加并发度限流）。
- **超时与取消透传**：`fetch` 或远程调用必须传入 `AbortSignal`（如 `AbortSignal.timeout(10_000)` 或在组件卸载/路由切换时 `controller.abort()`），防止慢请求竞态覆盖新数据（Race Condition）。
- **确定性清理副作用**：所有 `addEventListener`、`setInterval / setTimeout`、`ResizeObserver`、`WebSocket` 与状态订阅必须在销毁生命周期（`onUnmounted` / `useEffect` cleanup / `AbortSignal`）中对称清理。

---

## 4. Node.js / 服务端专项要点

- **绝不阻塞事件循环**：服务端请求路径严禁调用 `fs.*Sync`、`child_process.execSync`、同步加密压缩或超长正则回溯；CPU 密集任务移交 `worker_threads` 或外部队列。
- **现代内置 API 优先**：优先使用现代运行时原生能力（`node:fs/promises`、`node:path`、`crypto.randomUUID()`、原生 `fetch`、`structuredClone`），避免为简单操作引入过时臃肿的 npm 小包。
- **优雅停机（Graceful Shutdown）**：常驻服务监听 `SIGINT / SIGTERM`，停止接收新流量、等待在途请求完成并有序关闭数据库连接池。
