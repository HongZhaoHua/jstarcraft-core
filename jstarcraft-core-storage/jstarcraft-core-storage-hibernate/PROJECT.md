# jstarcraft-core-storage-hibernate（PROJECT.md）

> 动这个子项目之前阅读。只写长期稳定的内容：子项目的定位、结构、依赖。类的职责放各模块的 MODULE.md，未处置的问题放各模块的 ISSUES.md。

## 1. 定位

`StorageAccessor` 在 Hibernate 5（关系型）上的实现：持有 `SessionFactory`，经 Spring ORM 的 `HibernateTemplate` 执行会话操作，把契约的增删查改、索引条件查询、交集/并集、分页与遍历翻译成 HQL 与 JPA Criteria。被 `jstarcraft-core-transaction` 在 compile 作用域依赖，也被 `jstarcraft-core-cache` 与 `jstarcraft-core-storage-mybatis` 的测试用作建表与映射工具。

## 2. 结构

主代码只有单包 `com.jstarcraft.core.storage.hibernate`（契约详见 [MODULE.md](src/main/java/com/jstarcraft/core/storage/hibernate/MODULE.md)）：

- `HibernateAccessor` / `HibernateMetadata`：契约实现与元信息。
- `Camel2SnakeStrategy`：Hibernate 物理命名策略，驼峰转蛇形。
- `JsonType` / `ZipJsonType`：把复杂对象字段以 JSON（TEXT 列）或压缩 JSON（BLOB 列）落库的 Hibernate UserType。

顶层包里有设计笔记 `hibernate.txt`（ddl-auto、继承映射、PhysicalNamingStrategy 等参考链接）。本子项目没有 schema 包，不提供自定义 Spring XML 命名空间。

## 3. 依赖

- 项目内：`jstarcraft-core-storage-api`（compile）。
- 外部（compile）：`org.hibernate:hibernate-core` 5.6.10.Final、`org.hibernate:hibernate-java8` 5.6.10.Final、`org.springframework:spring-orm` 5.3.13（版本由聚合器 pom 管理）。
- 测试：junit、spring-test、`commons-dbcp2`、`h2`、`mysql-connector-java`、log4j2 桥接。
- 被谁依赖：`jstarcraft-core-transaction`（compile）、`jstarcraft-core-cache`（test）、`jstarcraft-core-storage-mybatis`（test）。

## 4. 构建与运行

Maven 坐标 `com.jstarcraft:jstarcraft-core-storage-hibernate:1.0`。单独构建用仓库根目录的 `mvn -pl jstarcraft-core-storage/jstarcraft-core-storage-hibernate -am <目标>`。测试使用内嵌 H2（`jdbc.properties` 配置 `jdbc:h2:nio:/target/database/test`、`hbm2ddl.auto=create-drop`、dbcp2 连接池），MySQL 驱动在测试 classpath 可切换，不需要外部服务。使用方入口没有自定义命名空间：直接以 `<bean>` 声明 `HibernateAccessor`，构造参数注入 Spring ORM `LocalSessionFactoryBean` 产出的 SessionFactory；类上有 `@Transactional`，需要配 Hibernate 事务管理并启用 `tx:annotation-driven`（见测试用 `HibernateAccessorTestCase-context.xml`）。
