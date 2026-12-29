# jstarcraft-core-transaction（PROJECT.md）

> 动这个子项目之前阅读。只写长期稳定的内容：子项目的定位、结构、依赖。类的职责放各模块的 MODULE.md，未处置的问题放各模块的 ISSUES.md。

## 1. 定位

提供基于多种存储与协调中间件的分布式锁执行框架，以 `TransactionManager.execute(definition, task)` 统一封装加锁、任务执行、超时与异常回滚以及解锁流程。

## 2. 结构

顶层包 `com.jstarcraft.core.transaction`（契约见 [MODULE.md](src/main/java/com/jstarcraft/core/transaction/MODULE.md)），包含：

- `com.jstarcraft.core.transaction`：核心抽象 `TransactionManager`、锁定义 `TransactionDefinition` 与任务接口 `TransactionTask`。
- `com.jstarcraft.core.transaction.exception`：以 `TransactionException` 为根的 5 个异常类（过期、加锁、解锁、任务异常）。
- 已实现后端（9 个包）：`cassandra`、`consul`、`elasticsearch`、`etcd`、`hazelcast`、`hibernate`、`mongo`、`redis`、`zookeeper`（其中 `hazelcast`、`hibernate`、`mongo` 另含各自存储用的 `XxxTransactionDefinition`）。
- 仅有笔记、暂无代码的包（2 个）：`couchbase`（`couchbase.txt`）、`dynamo`（`dynamo.txt`）。

## 3. 依赖

- 项目内 compile 依赖：`jstarcraft-core-storage-hibernate`、`jstarcraft-core-storage-mongo`（供 Hibernate 与 Mongo 锁管理器及其持久化定义类使用）。
- 外部 optional 依赖（使用对应后端时由使用方自行引入）：`java-driver-core` 4.3.1 与 `java-driver-query-builder` 4.6.0（Cassandra）、`consul-api` 1.4.5、`java-client` 2.7.14（Couchbase）、`elasticsearch-rest-high-level-client` 7.7.1、`jetcd-all` 0.5.3、`hazelcast` 3.11.2、`redisson` 3.17.4、`jedis` 3.1.0、`curator-framework` 5.1.0。
- test 依赖：`junit` 4.13.1、`spring-test` 5.3.13、`embedded-redis` 0.7.3、`cassandra-unit` 4.3.1.0、`commons-dbcp2` 2.6.0、`h2` 2.1.214、`mysql-connector-java` 8.0.30、`embedded-elasticsearch` 2.10.0、`de.flapdoodle.embed.mongo` 3.4.8、`curator-test` 4.2.0 与 Log4j2 桥接器。
- 被谁依赖：仓库内无其他子项目依赖本子项目。

## 4. 构建与运行

- Maven 坐标：`com.jstarcraft:jstarcraft-core-transaction:1.0`（jar）。
- 单独构建：仓库根目录执行 `mvn -pl jstarcraft-core-transaction -am test-compile`（JDK 1.8，UTF-8）。
- 运行测试：`TransactionTestSuite` -> `TransactionManagerTestSuite` 覆盖 9 种后端；Cassandra、Elasticsearch（6.8.8）、Hazelcast、Hibernate（H2）、MongoDB（Flapdoodle）、ZooKeeper（Curator `TestingServer`）使用内嵌实例，而 Consul（`localhost:8500`）、etcd（`127.0.0.1:2379`）、Redis（`127.0.0.1:6379`）的 `XxxTransactionManagerTestCase` 需要本地服务；`JedisTestCase`/`RedissonTestCase` 自启内嵌 Redis。
- 对外入口：按所选中间件实例化对应 `XxxTransactionManager`，构造 `TransactionDefinition` 与 `TransactionTask` 后调用 `execute(...)`（或直接调用 `lock`/`unlock`）；本子项目无 Spring XML 自定义命名空间。
