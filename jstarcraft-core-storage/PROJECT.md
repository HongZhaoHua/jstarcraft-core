# jstarcraft-core-storage（PROJECT.md）

> 动这个子项目之前阅读。只写长期稳定的内容：子项目的定位、结构、依赖。类的职责放各模块的 MODULE.md，未处置的问题放各模块的 ISSUES.md。

## 1. 定位

storage 板块的聚合器（`packaging=pom`），自身没有任何代码。storage 整体提供统一的关系型、文档型、图型、键值型存储访问抽象：契约（`StorageAccessor` / `StorageMetadata`）定义在 `jstarcraft-core-storage-api`，8 个嵌套子项目各自面向一种存储落地（gremlin 子项目尚无实现）；`jstarcraft-core-cache` 以该契约为持久层接口。

## 2. 结构

9 个嵌套 jar 子项目：

- [jstarcraft-core-storage-api](jstarcraft-core-storage-api/PROJECT.md)：存储访问契约与异常，整个板块的核心。
- [jstarcraft-core-storage-berkeley](jstarcraft-core-storage-berkeley/PROJECT.md)：键值型，Berkeley DB JE 内嵌实现。
- [jstarcraft-core-storage-elasticsearch](jstarcraft-core-storage-elasticsearch/PROJECT.md)：文档型，Elasticsearch 实现。
- [jstarcraft-core-storage-gremlin](jstarcraft-core-storage-gremlin/PROJECT.md)：图型，面向 TinkerPop Gremlin；目前没有主代码，只有一个测试用例。
- [jstarcraft-core-storage-hibernate](jstarcraft-core-storage-hibernate/PROJECT.md)：关系型，Hibernate 5 实现。
- [jstarcraft-core-storage-lucene](jstarcraft-core-storage-lucene/PROJECT.md)：文档型，Lucene 内嵌实现。
- [jstarcraft-core-storage-mongo](jstarcraft-core-storage-mongo/PROJECT.md)：文档型，MongoDB 实现。
- [jstarcraft-core-storage-mybatis](jstarcraft-core-storage-mybatis/PROJECT.md)：关系型，MyBatis-Plus 实现。
- [jstarcraft-core-storage-neo4j](jstarcraft-core-storage-neo4j/PROJECT.md)：图型，Neo4j 实现。

基目录自己的 `src/` 是旧副本，不被任何 pom 引用，不参与构建；同级的 `jstarcraft-core-storage-cassandra`、`-couchbase`、`-dynamo`、`-hbase` 目录只有 txt 笔记，同样不在构建里。

## 3. 依赖

聚合器自身不声明依赖，只通过 `dependencyManagement` 统一管理嵌套子项目的第三方版本（仓库根 pom 不管这些）：

- 键值型：`com.sleepycat:je` 18.3.12、`org.apache.hbase:hbase-client` 2.2.3。
- 关系型：`org.hibernate:hibernate-core` 与 `hibernate-java8` 5.6.10.Final、`org.springframework:spring-orm` 5.3.13、`com.baomidou:mybatis-plus` 3.1.0。
- 文档型：`org.apache.lucene:lucene-*`（core、codecs、analyzers-common、queryparser、highlighter、suggest）8.6.2、`spring-data-elasticsearch` 4.1.15、`spring-data-mongodb` 2.2.13.RELEASE、`spring-tx` 5.3.13。
- 图型：`org.neo4j:neo4j` 3.5.13、`neo4j-ogm-core` 3.2.17、`spring-data-neo4j` 5.3.5.RELEASE、`janusgraph-inmemory` 0.5.2（optional）、`gremlin-driver` 与 `tinkergraph-gremlin` 3.4.8（后者 optional）。
- 分库分表：`sharding-jdbc-spring` 与 `sharding-jdbc-core` 4.1.1（optional）。
- 项目内：`jstarcraft-core-codec`、`jstarcraft-core-common` 1.0。

被谁依赖：`jstarcraft-core-cache`（compile 依赖 api，test 依赖 berkeley/hibernate/mongo/mybatis）、`jstarcraft-core-transaction`（compile 依赖 hibernate/mongo）。

## 4. 构建与运行

Maven 坐标 `com.jstarcraft:jstarcraft-core-storage:1.0`，packaging=pom。在本目录执行 `mvn -o -B test-compile` 会构建聚合器加全部嵌套子项目（reactor 共 10 个工程，已验证离线可编译）。单独构建某个嵌套子项目用仓库根目录的 `mvn -pl jstarcraft-core-storage/<子项目名> -am <目标>`。使用方入口是 `jstarcraft-core-storage-api` 的 `StorageAccessor` 接口；各实现子项目的装配方式（Spring XML 命名空间或 bean 声明）见各自 PROJECT.md。
