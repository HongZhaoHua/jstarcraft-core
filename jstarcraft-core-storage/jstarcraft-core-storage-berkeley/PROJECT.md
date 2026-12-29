# jstarcraft-core-storage-berkeley（PROJECT.md）

> 动这个子项目之前阅读。只写长期稳定的内容：子项目的定位、结构、依赖。类的职责放各模块的 MODULE.md，未处置的问题放各模块的 ISSUES.md。

## 1. 定位

`StorageAccessor` 在 Berkeley DB Java Edition（Oracle 内嵌键值库，`com.sleepycat:je`）上的实现：应用进程内嵌一个 JE `Environment`，实体以 JE 注解声明并按贮存（EntityStore）分组持久化；在契约之外补齐了方法级事务切面、乐观版本控制、日志备份与模型变更数据迁移，是本仓库中功能最重的 storage 实现。

## 2. 结构

主代码包 `com.jstarcraft.core.storage.berkeley` 及其子包（契约详见 [MODULE.md](src/main/java/com/jstarcraft/core/storage/berkeley/MODULE.md)）：

- `berkeley`：核心，`BerkeleyAccessor` / `BerkeleyManager` / `BerkeleyMetadata` 与事务器、隔离级别、版本缓存。
- `annotation`：`@BerkeleyConfiguration`（贮存名 + 版本字段）、`@BerkeleyTransaction`（事务参数）。
- `aspect`：`TransactionAspect` / `TransactionContext`，`@BerkeleyTransaction` 的 AspectJ 切面。
- `exception`：5 个异常，直接继承 `StorageException`。
- `memorandum`：`Memorandum` / `FileMemorandum`，基于 DbBackup 的备份与恢复。
- `migration`：`Migrator` 等，模型变更时的 RawStore 级数据迁移。
- `schema`：`BerkeleyAccessorFactory` / `BerkeleyXmlParser` / `BerkeleyXmlHandler`，Spring XML 装配。

顶层包里有设计笔记 `berkeley.txt`（JE 配置与官方文档链接）。`src/main/resources` 提供 `berkeley.xsd` 与 `META-INF/spring.handlers`、`spring.schemas`。

## 3. 依赖

- 项目内：`jstarcraft-core-storage-api`（compile）。
- 外部：`com.sleepycat:je` 18.3.12（版本由聚合器 pom 管理）。
- 测试：junit、spring-test、log4j2 桥接（log4j-slf4j-impl、log4j-jcl）。
- 被谁依赖：`jstarcraft-core-cache`（test 作用域）。

## 4. 构建与运行

Maven 坐标 `com.jstarcraft:jstarcraft-core-storage-berkeley:1.0`。单独构建用仓库根目录的 `mvn -pl jstarcraft-core-storage/jstarcraft-core-storage-berkeley -am <目标>`。测试是内嵌式：JE 数据目录在本地文件系统（测试配置为 `target/database`，属性来自 `berkeley.properties`），不需要外部中间件。使用方入口是 Spring XML 命名空间 `http://www.jstarcraft.com/core/storage/berkeley`：元素 `berkeley:configuration`（属性 directory、properties、readOnly、writeDelay、temporary、versionKeep，内嵌 `berkeley:scan` 的 `berkeley:package`/`berkeley:class`）经 `BerkeleyXmlParser` 生成 `BerkeleyAccessorFactory`（FactoryBean），容器刷新时 `start()`、关闭时 `stop()`；事务方法上加 `@BerkeleyTransaction` 并启用 AspectJ 切面。
