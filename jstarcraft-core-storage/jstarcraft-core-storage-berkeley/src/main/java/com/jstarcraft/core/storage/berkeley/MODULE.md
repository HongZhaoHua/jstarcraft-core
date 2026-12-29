# com.jstarcraft.core.storage.berkeley 契约（MODULE.md）

> 动这个模块之前阅读。只写长期稳定的内容：核心接口、核心类的职责与关系，仍然生效的设计决策。未处置的问题放同目录的 ISSUES.md。

## 1. 定位与边界

本模块是 `StorageAccessor` 在 Berkeley DB JE（内嵌键值库）上的实现（子项目级信息见 [PROJECT.md](../../../../../../../../PROJECT.md)）：实体用 JE 的 `@Entity` / `@Persistent` 注解声明，持久化进 `Environment` + `EntityStore`，并提供方法级事务切面、乐观版本控制、日志备份（`memorandum`）与模型变更迁移（`migration`）。不负责关系型/文档型/图型存储，不提供 SQL；数据目录与 JE 属性由 Spring XML 装配时给定。子包 `annotation`、`aspect`、`exception`、`memorandum`、`migration`、`schema` 的职责见第 2 节。

## 2. 核心接口与核心类

**BerkeleyAccessor**
- 角色：`StorageAccessor` 的 JE 实现，使用方持有的总入口。
- 职责：`start()` 时创建 `Environment`，按 `@BerkeleyConfiguration.store()` 分组创建 `EntityStore` 并为每个实体构建 `BerkeleyManager`；全部 CRUD/查询方法按 `Class<T>` 找到 manager 执行，并自动携带 `ThreadLocal` 中的当前事务；`openTransactor` / `closeTransactor` 管理线程绑定的事务；带版本字段的 `updateInstance` 与正常提交走 `checkVersions` 版本冲突检查（冲突抛 `BerkeleyVersionException`）；`stop()` 同步并关闭全部 store 与环境。构造时把传入类型分类为 entity / persistent / proxy，未注解的类型直接拒绝。
- 相关：持有 `BerkeleyManager` 映射、`BerkeleyMetadata` 集合与版本缓存；`TransactionAspect` 经它开关事务，`BerkeleyMonitor` 向它注册。

**BerkeleyManager**
- 角色：每实体一个的执行器，真正的 JE 操作都在这里。
- 职责：持有 `PrimaryIndex` 与按 `@SecondaryKey` 建的 `SecondaryIndex`；按索引的条件查询在 `StoredSortedMap` 上做 subMap / duplicates，覆盖 All、Between、Equal、Higher、In、Lower、Unequal；交集用 `EntityJoin`，并集逐条件遍历子索引；分页与迭代用 `EntityCursor`。
- 相关：由 `BerkeleyAccessor` 创建与调用；索引信息来自 `BerkeleyMetadata`。

**BerkeleyMetadata**
- 角色：`StorageMetadata` 的 JE 实现。
- 职责：从 `@PrimaryKey` / `@SecondaryKey` / `@Entity` / `@BerkeleyConfiguration` 提取主键、次键、贮存名、贮存类型（支持子类实体，`storeClass` 区别于 `ormClass`）与版本字段；静态 `instanceOf` 按 Class 缓存；提供主键值与版本值的反射读写。
- 相关：`BerkeleyAccessor.start()` 构建；版本字段供 `BerkeleyVersion` 读写。

**BerkeleyTransactor / BerkeleyIsolation**
- 角色：事务封装与隔离级别枚举。
- 职责：Transactor 包装 JE `Transaction`，并暂存本次事务读到的版本信息；Isolation 把 READ_UNCOMMITTED / READ_COMMITTED / REPEATABLE_READ / SERIALIZABLE 翻译为 JE 的 `TransactionConfig` / `CursorConfig` / `LockMode`。
- 相关：`BerkeleyAccessor.openTransactor` 创建；`BerkeleyMonitor` 观察其开关与成败。

**TransactionAspect / TransactionContext**
- 角色：`@BerkeleyTransaction` 的 AspectJ 环绕切面与其运行上下文。
- 职责：切面按线程绑定 `TransactionContext`，以计数器支持嵌套调用（只有最外层开关事务）；计数归零时提交或回滚；出现 `LockConflictException` 时等待 `conflictWait` 毫秒再重试，至多 `tryTimes` 次。
- 相关：注入 `BerkeleyAccessor`；注解 `@BerkeleyTransaction(isolation, conflictWait, tryTimes)` 提供参数。

其余类以表列出：

| 类名 | 职责 |
| --- | --- |
| BerkeleyConfiguration | 实体类注解：`store` 贮存名 + `version` 版本字段（须为 Integer）。 |
| BerkeleyTransaction | 方法注解：隔离级别、冲突等待毫秒、尝试次数。 |
| BerkeleyIdentification / BerkeleyVersion | 包私有：版本缓存键（类+主键）与缓存条目（提交时版本递增并写回实例）。 |
| BerkeleyMonitor | 事务回调接口：notifyOpen / notifySuccess / notifyFailure / notifyClose。 |
| BerkeleyAccessorFactory | FactoryBean：创建 BerkeleyAccessor，监听容器事件驱动 start/stop。 |
| BerkeleyXmlParser / BerkeleyXmlHandler | 解析 `berkeley:configuration` 与 `berkeley:scan`，扫描 @Entity/@Persistent 类型。 |
| Memorandum / FileMemorandum | 备份契约与文件实现：先 checkpoint 再 DbBackup 拷贝日志，按时间目录恢复与过期清理。 |
| Migrator | 迁移入口：拷贝旧环境、按仓储在新环境重建实体、经转换器把旧数据写入新环境。 |
| MigrationContext / MigrationReadTask / MigrationWriteTask / MigrationCounter | 迁移流水线：读线程池批量读 RawStore、写线程池批量写入、队列与计数控速。 |
| MigrationConverter / BerkeleyConverter / IgnoreConverter | 转换器契约；默认实现按新模型逐字段转换；IgnoreConverter 跳过不迁移。 |
| exception 包 5 个异常 | 直接继承 `StorageException`：Memorandum / Migration / Operation / State / Version。 |

## 3. 协作关系

一次典型使用过程：

1. Spring XML 写 `<berkeley:configuration directory=... properties=... versionKeep=...>` 加 `<berkeley:scan>`，`BerkeleyXmlParser` 生成 `BerkeleyAccessorFactory`。
2. 容器 `ContextRefreshedEvent` 触发 `BerkeleyAccessor.start()`：建 Environment，按贮存分组建 EntityStore，为每个实体建 `BerkeleyMetadata` 与 `BerkeleyManager`。
3. 业务方法标 `@BerkeleyTransaction`，`TransactionAspect` 开启事务并绑定当前线程。
4. 业务代码调 `accessor.getInstance(...)` / `queryInstances(...)` 等，`BerkeleyAccessor` 取线程上的 `BerkeleyTransactor`，委派 `BerkeleyManager` 在主键/次键索引上执行。
5. `updateInstance` 时若实体声明版本字段，先在 `BerkeleyAccessor` 的版本缓存比对版本，冲突则回滚并抛 `BerkeleyVersionException`；提交成功后版本递增并按 `versionKeep` 延迟出缓存。
6. 切面退出时 `closeTransactor`：有异常则 abort，否则版本校验后 commit，并通知 `BerkeleyMonitor`。
7. 运维另走 `FileMemorandum`（备份/恢复/清理）与 `Migrator`（模型变更迁移）。

## 4. 设计决策

- 事务模型：`@BerkeleyTransaction` + AspectJ 环绕切面，无嵌套事务，只有最外层注解生效。理由：BerkeleyTransaction.java 的 Javadoc 明确说明。日期：未记录（2026-12-14 扫描确认仍生效）。
- 事务绑定线程：`ThreadLocal<BerkeleyTransactor>` 携带事务，同线程的 CRUD 自动加入当前事务。理由：代码结构（BerkeleyAccessor.java 的 transactors 字段与 openTransactor / closeTransactor）。日期：未记录（2026-12-14 扫描确认仍生效）。
- 乐观版本控制：实体经 `@BerkeleyConfiguration(version=...)` 声明 Integer 版本字段，更新前在内存版本缓存比对，冲突抛异常；缓存条目延迟清除。理由：代码结构（BerkeleyAccessor.checkVersions 与 versionQueue）。日期：未记录（2026-12-14 扫描确认仍生效）。
- 实体注册双注解：JE `@Entity`（或 `@Persistent`）声明持久化，`@BerkeleyConfiguration` 声明贮存与版本，缺一不可。理由：代码结构（BerkeleyMetadata 构造器的检查）。日期：未记录（2026-12-14 扫描确认仍生效）。
- 迁移读旧库用 RawStore 原始数据而非旧实体类，转换器按新模型逐字段填充；迁移期间把缓存设到最低以提高插入效率。理由：Migrator 类 Javadoc 的迁移流程说明。日期：未记录（2026-12-14 扫描确认仍生效）。
