# SQL 与数据库工程规范（PostgreSQL · MySQL · SQLite · ORM）

适用于关系型数据库表结构设计、索引优化、ORM 数据访问层与平滑迁移脚本编写。

---

## 1. Schema 表结构与数据类型严谨性

- **精确字段类型（零模糊偷懒）**：
  - **金额与财务指标**：100% 使用精确类型 `NUMERIC(p, s) / DECIMAL(p, s)` 或以最小货币单位存储 `BIGINT`（如分），**绝对禁止使用 `FLOAT / REAL / DOUBLE`**。
  - **时间字段**：统一存储 UTC 时间（PostgreSQL 首选 `TIMESTAMPTZ`，MySQL `DATETIME(3)/TIMESTAMP` 明确 UTC 约定，SQLite 统一 ISO-8601 UTC 字符串或整数毫秒时间戳），每张核心业务表标配 `created_at` 与 `updated_at`。
  - **非空与约束下沉**：绝大部分业务列应显式声明 `NOT NULL`（确有业务“未知/未设置”语义才允许 `NULL`）；唯一业务键必须落物理 `UNIQUE` 索引/约束，**严禁只靠应用层先 `SELECT` 判重再 `INSERT`**（并发下必产生脏重复数据！）。

---

## 2. 索引设计与高性能查询（反 ORM 慢查询灾难）

- **封杀 N+1 循环查询**：**严禁在应用层 `for` 循环中逐条查询关联表或逐条 `INSERT/UPDATE`**！一对多/多对一关联读取必须使用 `WHERE id IN (...)` 批量预加载或显式 `JOIN`，批量写入使用 Batch Insert / Upsert。
- **拒绝生产无脑 `SELECT *` 与无界全表扫描**：
  - 大宽表（尤含大 `TEXT / JSONB / BLOB` 列）列表查询只投影所需字段；
  - **在线查询强制 `LIMIT` vs 全量批处理游标分块**：面向前端/API 的单次列表读取**必须强制带 `LIMIT` 上限**（深分页改用基于游标的 `WHERE (created_at, id) < (?, ?) ORDER BY created_at DESC, id DESC LIMIT ?` Keyset Pagination）；而**后台对账、迁移、全量导出严禁单条 SQL 硬塞 `LIMIT` 静默漏数据**，必须改用数据库聚合计算或按主键游标循环分批拉取（如每批 `WHERE id > :last_id ORDER BY id ASC LIMIT 1000`）。
- **索引命中纪律**：
  - 所有外键关联列、高频 `WHERE` 过滤列与 `ORDER BY` 排序列必须建立匹配索引（复合索引遵循最左前缀与等值列在前原则）；
  - **避免在索引列上套函数或做隐式类型转换**（如 `WHERE DATE(created_at) = ...` 会导致索引失效，应改写为范围查询 `created_at >= ... AND created_at < ...`）。

---

## 3. 安全迁移与事务一致性

- **100% 版本化迁移脚本（Migrations）**：任何表、列、索引变更必须落盘为有序的版本迁移文件，**严禁手改数据库结构或依赖生产环境 ORM `AutoMigrate / ddl-auto=update` 黑盒改表**。
- **向后兼容平滑变更（Expand & Contract）**：在线演进字段时优先采用“先增兼容新列 → 双写/迁移代码 → 下线旧列”的分步策略，严禁在无备份评估下直接生成 `DROP TABLE / DROP COLUMN` 破坏性脚本。
- **防死锁与短事务**：同一事务更新多行/多表时按固定主键顺序加锁；长耗时报表统计与批量归档走只读副本或分批小事务（Chunking），避免长事务锁表拖垮线上读写。
