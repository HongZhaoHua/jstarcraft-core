# com.jstarcraft.core.transaction 契约（MODULE.md）

> 动这个模块之前阅读。只写长期稳定的内容：核心接口、核心类的职责与关系，仍然生效的设计决策。未处置的问题放同目录的 ISSUES.md。

## 1. 定位与边界

- 负责定义分布式锁的执行模板、锁时间边界、任务回滚回调及多种后端中间件的加锁/解锁实现。
- 不负责分布式事务两阶段提交、锁自动续期（Watchdog）与可重入锁；不引入 Spring XML 装配。子项目概览见 [PROJECT.md](../../../../../../../PROJECT.md)。

## 2. 核心接口与核心类

**TransactionManager**
- 角色：分布式锁管理器抽象基类。
- 职责：通过模板方法 `execute(TransactionDefinition, TransactionTask)` 固定“加锁→正向执行→超时校验→异常回滚→解锁”流程；定义抽象方法 `lock` 与 `unlock`，契约要求加解锁失败分别抛出 `TransactionLockException` 与 `TransactionUnlockException`。
- 相关：接收 `TransactionDefinition` 与 `TransactionTask`，由 9 个中间件子类实现具体加解锁机制。

**TransactionDefinition**
- 角色：单次加锁请求的参数值对象。
- 职责：承载锁名称 `name`、必选的最大锁定截止时间 `most`（`Instant`）与可选的最小锁定时间 `least`（默认 `Instant.now()`）。
- 相关：作为 `TransactionManager.execute`/`lock`/`unlock` 的输入，并用于构造各后端持久化锁记录。

**TransactionTask**
- 角色：受锁保护的业务任务回调接口。
- 职责：定义正常执行逻辑 `onForward()` 与异常/超时回滚逻辑 `onBackward(Exception)`。
- 相关：由 `TransactionManager.execute` 在持有锁期间调度。

### 异常与后端存储定义

| 名称 | 职责 |
| --- | --- |
| `TransactionException` 及 4 个子类 | 模块运行时异常根类，细分 `TransactionLockException`、`TransactionUnlockException`、`TransactionExpiredException`、`TransactionTaskException` |
| `HazelcastTransactionDefinition` | 独立 `Serializable` 值对象（`name`、`most`），作为 Hazelcast `IMap` 的存储条目（不继承 `TransactionDefinition`） |
| `HibernateTransactionDefinition` | 独立 JPA `@Entity`（实现 `IdentityObject<String>`，含 `LOCK_HQL`/`UNLOCK_HQL` 命名查询），映射数据库锁表（不继承 `TransactionDefinition`） |
| `MongoTransactionDefinition` | 独立 Spring Data `@Document`（实现 `IdentityObject<String>`，`most` 存毫秒时间戳），映射 MongoDB 锁文档（不继承 `TransactionDefinition`） |

其余 6 种后端直接将 `TransactionDefinition` 的 `name` 与 `most` 编码为原生指令、脚本参数、会话/租约或临时节点，无需额外的持久化定义类。

### 各后端实现机制

| 管理器 | 底层机制 |
| --- | --- |
| `CassandraTransactionManager` | 需先 `create(names)` 预建行（`jstarcraft.CassandraTransactionDefinition`）；`lock`/`unlock` 用 LWT 条件 `UPDATE` 比较并更新 `most` |
| `ConsulTransactionManager` | `lock` 创建 Session（`setLockDelay(0)`、`setBehavior(Behavior.DELETE)`），再以 `setAcquireSession(lease)` 写 KV，`ThreadLocal` 存会话 ID；`unlock` 校验 Session 有效后销毁 |
| `ElasticsearchTransactionManager` | 默认索引 `jstarcraft`/类型 `ElasticsearchTransactionDefinition`；`lock` 用 Painless 脚本 `UpdateRequest` + `upsert`（`IMMEDIATE` 刷新）在 `most<=now` 时更新 `most`，`unlock` 在 `most>now` 时将 `most` 置为 `now` |
| `EtcdTransactionManager` | `lock` 申请租约并调 `LockClient.lock`（1000ms 超时），`ThreadLocal` 存租约 ID；`unlock` 校验剩余 TTL > 0 后撤销租约 |
| `HazelcastTransactionManager` | 操作 `IMap<String, HazelcastTransactionDefinition>`（默认 `jstarcraft`）；`lock`/`unlock` 均先 `IMap.lock(name)`，再校验是否为空/过期并写入或删除条目 |
| `HibernateTransactionManager` | 依赖 `HibernateAccessor`，需先 `create(names)` 预建记录；`lock`/`unlock` 执行 `LOCK_HQL`/`UNLOCK_HQL` 条件更新 `most` 并校验影响行数为 1 |
| `MongoTransactionManager` | 依赖 `MongoAccessor`，需先 `create(names)` 预建文档；`lock`/`unlock` 按 `_id` 与 `most` 条件执行原子 `update` 并校验修改数为 1 |
| `RedisTransactionManager` | 依赖 Redisson `RScript` 预加载并按 SHA1 执行两段 Lua 脚本：`lock` 执行 `SET key most PX expire NX`，`unlock` 校验值相等后 `DEL` |
| `ZooKeeperTransactionManager` | `lock` 创建 `EPHEMERAL` 节点 `<path>/<name>`（默认根 `/jstarcraft`）并向全局 `SensitivityQueue` 清理线程入队到期删除任务；`unlock` 标记 `ThreadLocal` 状态并删除节点 |

## 3. 协作关系

1. 调用方按目标中间件创建 `XxxTransactionManager`（Cassandra、Hibernate、Mongo 需先调用 `create(names)` 预建锁记录）。
2. 调用方构造包含锁名称与截止时间 `most` 的 `TransactionDefinition`，连同 `TransactionTask` 传入 `TransactionManager.execute(definition, task)`。
3. `execute` 先调用子类 `lock(definition)`；加锁成功后执行 `task.onForward()`，并在返回后检查 `Instant.now().isAfter(definition.getMost())`，超时则抛 `TransactionExpiredException`。
4. 若执行异常或超时，记录日志并调用 `task.onBackward(exception)` 尝试回滚；无论成功与否，最终在 `finally` 中调用子类 `unlock(definition)` 释放锁。

## 4. 设计决策

- **模板方法统一锁执行流程**：`TransactionManager.execute` 固定加锁、执行、超时判断、回滚与解锁顺序，各后端仅负责原子 `lock`/`unlock` 及对应异常转换。理由：代码与笔记中未说明（出处：`TransactionManager.java`）。日期：未记录（2026-12-14 扫描确认仍生效）。
- **Redis 与 ZooKeeper 采用轻量原生实现**：仅分别基于 Lua 脚本与临时节点提供与统一模型一致的超时锁，不二次封装 Redisson 锁与 Curator Recipes 锁。理由：Redisson 与 Curator Recipes 已提供多种锁方案，不再重复封装（出处：`RedisTransactionManager.java`、`ZooKeeperTransactionManager.java` Javadoc）。日期：未记录（2026-12-14 扫描确认仍生效）。
- **存储型后端采用预建记录 + 条件更新**：Cassandra、Hibernate、Mongo 均通过 `create`/`delete` 维护锁行或文档，并以时间戳条件更新实现原子抢锁与释放。理由：代码与笔记中未说明（出处：`CassandraTransactionManager.java`、`HibernateTransactionManager.java`、`MongoTransactionManager.java`）。日期：未记录（2026-12-14 扫描确认仍生效）。
