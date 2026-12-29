# jstarcraft-core-storage-elasticsearch（PROJECT.md）

> 动这个子项目之前阅读。只写长期稳定的内容：子项目的定位、结构、依赖。类的职责放各模块的 MODULE.md，未处置的问题放各模块的 ISSUES.md。

## 1. 定位

把 spring-data-elasticsearch 的仓储与模板能力包装成 jstarcraft-core-storage-api 的 `StorageAccessor` 实现：以 spring-data-elasticsearch 注解（`@Document`/`@Id`/`@Version`/`@Field`）标记的实体为单位，在 Elasticsearch 索引上提供增删查改、条件检索、分页与计数。处于 storage 家族的文档型分支。

## 2. 结构

生效代码只有本子项目自己的 `src`（聚合器基目录下的 `src/` 是不参与构建的旧副本）。主代码只有 `com.jstarcraft.core.storage.elasticsearch` 一个包、两个类（`ElasticsearchAccessor`、`ElasticsearchMetadata`），没有 schema 包，见 [MODULE.md](src/main/java/com/jstarcraft/core/storage/elasticsearch/MODULE.md)。包内 `elasticsearch.txt`、`javassist.txt` 是作者收集的参考链接笔记。测试侧另有 `converter` 包（`EncodeJsonProxy`、`DecodeJsonProxy`、`AbstractConverter`），运行时生成 JSON 编解码转换器。

## 3. 依赖

- 项目内：`jstarcraft-core-storage-api`。
- 外部：spring-data-elasticsearch 4.1.15（版本管理在聚合器 `jstarcraft-core-storage/pom.xml`，连带 elasticsearch-rest-high-level-client 7.7.1，版本管理在根 pom）；javassist 3.24.1-GA（compile 作用域，主代码当前未引用，测试侧 `EncodeJsonProxy`/`DecodeJsonProxy` 用它生成转换器类）。
- 测试：embedded-elasticsearch 2.10.0（内嵌启动 Elasticsearch 6.8.8）、spring-test、junit 4.13.1。
- 被谁依赖：仓库内没有其它子项目依赖本子项目（已核对全部 pom.xml）。

## 4. 构建与运行

- Maven 坐标：`com.jstarcraft:jstarcraft-core-storage-elasticsearch:1.0`。
- 单独构建：仓库根目录执行 `mvn -pl jstarcraft-core-storage/jstarcraft-core-storage-elasticsearch -am <目标>`。
- 运行测试需要 Elasticsearch 监听 `localhost:9200`：`ElasticsearchApiTestCase` 用 embedded-elasticsearch 在 `@BeforeClass` 启动 ES 6.8.8；`ElasticsearchAccessorTestCase` 经 Spring 注解上下文（`ElasticsearchAccessorTestCase-context.xml` 的 `component-scan` 扫到 `ElasticsearchAccessorConfigurer`）装配，`ElasticsearchAccessorConfigurer` 连接 `localhost:9200` 并为每个实体建索引和映射。
- 对外入口：`ElasticsearchAccessor`（构造参数为实体类集合与 `ElasticsearchOperations`）；使用方需自行构建 `ElasticsearchRestTemplate` 等模板并管理索引创建，实体标注 spring-data-elasticsearch 的 `@Document`、`@Id`、`@Version`、`@Field`。
