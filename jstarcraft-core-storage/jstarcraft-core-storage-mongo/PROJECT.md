# jstarcraft-core-storage-mongo（PROJECT.md）

> 动这个子项目之前阅读。只写长期稳定的内容：子项目的定位、结构、依赖。类的职责放各模块的 MODULE.md，未处置的问题放各模块的 ISSUES.md。

## 1. 定位

把 spring-data-mongodb 的 `MongoTemplate` 包装成 jstarcraft-core-storage-api 的 `StorageAccessor` 实现：以 `@Document` 实体为单位，把对象映射到 MongoDB 集合，提供增删查改、条件检索、分页、计数与流式遍历。处于 storage 家族的文档型分支，是被 `jstarcraft-core-transaction` 依赖的存储实现之一。

## 2. 结构

生效代码只有本子项目自己的 `src`（聚合器基目录下的 `src/` 是不参与构建的旧副本）。包划分如下：

- `com.jstarcraft.core.storage.mongo`：`MongoAccessor` 与 `MongoMetadata`，见 [MODULE.md](src/main/java/com/jstarcraft/core/storage/mongo/MODULE.md)。
- `com.jstarcraft.core.storage.mongo.schema`：Spring XML 命名空间装配（`MongoXmlHandler`、`MongoXmlParser`、`MongoAccessorFactory`）。

## 3. 依赖

- 项目内：`jstarcraft-core-storage-api`。
- 外部：spring-data-mongodb 2.2.13.RELEASE（排除了 spring-beans/context/core/expression/tx 五个 Spring 模块，避免与仓库统一的 Spring 版本冲突）、spring-tx 5.3.13（版本管理在聚合器 `jstarcraft-core-storage/pom.xml`）。
- 测试：de.flapdoodle.embed.mongo 3.4.8（内嵌 MongoDB，`MongodForTestsFactory` 启动 Version.Main.V3_5）、spring-test、junit 4.13.1。
- 被谁依赖：`jstarcraft-core-transaction`（compile 作用域，`MongoTransactionManager` 使用 `MongoAccessor`/`MongoMetadata`）；`jstarcraft-core-cache`（test 作用域）。

## 4. 构建与运行

- Maven 坐标：`com.jstarcraft:jstarcraft-core-storage-mongo:1.0`。
- 单独构建：仓库根目录执行 `mvn -pl jstarcraft-core-storage/jstarcraft-core-storage-mongo -am <目标>`。
- 运行测试不需要外部服务：`MongoAccessorConfigurer` 用 de.flapdoodle 内嵌 MongoDB（3.5 版本）并在其上构建 `MongoTemplate`；`MongoAccessorTestCase` 经 Spring 上下文（`MongoAccessorTestCase-context.xml`）装配。
- 对外入口：使用方的操作入口是 `MongoAccessor`（构造参数为实体类集合与 `MongoTemplate`）；Spring XML 命名空间 `http://www.jstarcraft.com/core/storage/mongo`，根元素 `<mongo:configuration>`（属性 `template` 引用 `MongoTemplate` bean，子元素 `<scan>` 下的 `<package>`/`<class>`），经 `META-INF/spring.handlers`、`spring.schemas` 注册，实体标注 spring-data-mongodb 的 `@Document`、`@Id`、`@Indexed`、`@Version`。
