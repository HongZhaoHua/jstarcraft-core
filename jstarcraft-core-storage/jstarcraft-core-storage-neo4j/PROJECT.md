# jstarcraft-core-storage-neo4j（PROJECT.md）

> 动这个子项目之前阅读。只写长期稳定的内容：子项目的定位、结构、依赖。类的职责放各模块的 MODULE.md，未处置的问题放各模块的 ISSUES.md。

## 1. 定位

基于 Neo4j-OGM 的图型存储子项目：把标注 `@NodeEntity`/`@RelationshipEntity` 的节点与关系实体经 `Session` 映射到 Neo4j 图库，实现 jstarcraft-core-storage-api 的 `StorageAccessor` 契约；节点和关系都是一等实体，条件检索通过拼接 Cypher 完成。

## 2. 结构

生效代码只有本子项目自己的 `src`（聚合器基目录下的 `src/` 是不参与构建的旧副本）。主代码只有 `com.jstarcraft.core.storage.neo4j` 一个包、两个类（`Neo4jAccessor`、`Neo4jMetadata`），没有 schema 包，见 [MODULE.md](src/main/java/com/jstarcraft/core/storage/neo4j/MODULE.md)。包内 `neo4j.txt`、`jena.txt` 是作者收集的图数据库参考链接笔记。测试侧的 `MockNode`/`MockRelation` 展示了图数据的建模方式（节点实体 + 关系实体，关系实体带 `@StartNode`/`@EndNode`）。

## 3. 依赖

- 项目内：`jstarcraft-core-storage-api`。
- 外部：neo4j 3.5.13、neo4j-ogm-core 3.2.17、spring-data-neo4j 5.3.5.RELEASE（版本管理在聚合器 `jstarcraft-core-storage/pom.xml`；主代码当前只直接使用 neo4j-ogm 的 API，spring-data-neo4j 仅在 pom 声明）。
- 测试：neo4j-ogm-embedded-driver 3.2.17（`EmbeddedDriver` 包着 `GraphDatabaseFactory` 的内嵌图库）、spring-test、junit 4.13.1。
- 被谁依赖：仓库内没有其它子项目依赖本子项目（已核对全部 pom.xml）。

## 4. 构建与运行

- Maven 坐标：`com.jstarcraft:jstarcraft-core-storage-neo4j:1.0`。
- 单独构建：仓库根目录执行 `mvn -pl jstarcraft-core-storage/jstarcraft-core-storage-neo4j -am <目标>`。
- 运行测试不需要外部服务：`Neo4jAccessorConfigurer` 用 `GraphDatabaseFactory` 建内嵌图库（本地目录 `./neo4j`，启动前删除），包成 neo4j-ogm 的 `EmbeddedDriver` 再建 `SessionFactory`。
- 对外入口：`Neo4jAccessor`（构造参数为 neo4j-ogm 的 `SessionFactory`）；实体标注 neo4j-ogm 的 `@NodeEntity`/`@RelationshipEntity`/`@Id`/`@Index`/`@Property`，使用方负责构建 `SessionFactory` 并在其扫描包内注册实体。
