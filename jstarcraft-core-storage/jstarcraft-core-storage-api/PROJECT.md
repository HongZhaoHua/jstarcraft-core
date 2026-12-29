# jstarcraft-core-storage-api（PROJECT.md）

> 动这个子项目之前阅读。只写长期稳定的内容：子项目的定位、结构、依赖。类的职责放各模块的 MODULE.md，未处置的问题放各模块的 ISSUES.md。

## 1. 定位

storage 板块的契约子项目：定义 `StorageAccessor` / `StorageMetadata` 等统一存储访问接口与异常，不含任何存储实现。其余 8 个 storage 子项目实现这里的接口（gremlin 子项目目前没有主代码），`jstarcraft-core-cache` 在 compile 作用域依赖它，把它当作持久层抽象。

## 2. 结构

主代码只有两个包（契约详见 [MODULE.md](src/main/java/com/jstarcraft/core/storage/MODULE.md)）：

- `com.jstarcraft.core.storage`：`StorageAccessor`、`StorageMetadata`、`StorageCondition`、`ConditionType`、`StoragePagination`、`StorageIterator`、`StorageCaseStrategy`。
- `com.jstarcraft.core.storage.exception`：异常根 `StorageException` 及 Access/Configuration/Query 三个细分异常。

包内有 `database.txt`、`dsl.txt`、`nosql.txt`、`sql.txt` 四份笔记，内容为数据库与查询框架的参考链接。本子项目没有测试。

## 3. 依赖

- 项目内：`jstarcraft-core-codec`、`jstarcraft-core-common`（compile，版本 1.0 由聚合器 pom 管理）。
- 外部：`sharding-jdbc-spring`（pom 类型）与 `sharding-jdbc-core` 4.1.1，均标记 `<optional>true</optional>`，使用分库分表功能时由使用方自行引入。
- 被谁依赖：`jstarcraft-core-cache`（compile）与全部 9 个 storage 实现子项目（compile）。

## 4. 构建与运行

Maven 坐标 `com.jstarcraft:jstarcraft-core-storage-api:1.0`。单独构建用仓库根目录的 `mvn -pl jstarcraft-core-storage/jstarcraft-core-storage-api -am <目标>`。本子项目没有可运行入口和 Spring 装配，使用方的起点是 `StorageAccessor` 接口及其实现子项目的装配方式（见各实现子项目的 PROJECT.md）。
