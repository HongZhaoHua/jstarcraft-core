# jstarcraft-core-storage-mybatis（PROJECT.md）

> 动这个子项目之前阅读。只写长期稳定的内容：子项目的定位、结构、依赖。类的职责放各模块的 MODULE.md，未处置的问题放各模块的 ISSUES.md。

## 1. 定位

`StorageAccessor` 在 MyBatis-Plus 3.1.0（关系型）上的实现：每个实体对应一个继承 `BaseMapper` 的 Mapper 接口，增删查改直接走 MyBatis-Plus 内置方法，条件查询翻译为 `QueryWrapper`，分页走 `selectPage`。被 `jstarcraft-core-cache` 在 test 作用域依赖。

## 2. 结构

主代码两个包（契约详见 [MODULE.md](src/main/java/com/jstarcraft/core/storage/mybatis/MODULE.md)）：

- `com.jstarcraft.core.storage.mybatis`：`MyBatisAccessor` / `MyBatisMetadata`，契约实现与元信息。顶层包里有设计笔记 `mybatis.txt`（MyBatis 与 MyBatis-Plus 参考链接）。
- `com.jstarcraft.core.storage.mybatis.schema`：`MyBatisAccessorFactory` / `MyBatisXmlParser` / `MyBatisXmlHandler`，Spring XML 命名空间装配。

`src/main/resources` 提供 `mybatis.xsd` 与 `META-INF/spring.handlers`、`spring.schemas`。

## 3. 依赖

- 项目内：`jstarcraft-core-storage-api`（compile）。
- 外部（compile）：`com.baomidou:mybatis-plus` 3.1.0、`org.springframework:spring-orm` 5.3.13（版本由聚合器 pom 管理）。
- 测试：junit、spring-test、`commons-dbcp2`、`h2`、`mysql-connector-java`、log4j2 桥接，另依赖 `jstarcraft-core-storage-hibernate`（测试里借 `Camel2SnakeStrategy` 与 `LocalSessionFactoryBean` 建表）。
- 被谁依赖：`jstarcraft-core-cache`（test 作用域）。

## 4. 构建与运行

Maven 坐标 `com.jstarcraft:jstarcraft-core-storage-mybatis:1.0`。单独构建用仓库根目录的 `mvn -pl jstarcraft-core-storage/jstarcraft-core-storage-mybatis -am <目标>`。测试使用内嵌 H2（`jdbc.properties` 配置 `jdbc:h2:nio:/target/database/test`、dbcp2 连接池），配套 `MybatisSqlSessionFactoryBean` 加 `PaginationInterceptor`（dialectType=h2）与 `SqlSessionTemplate`，MySQL 驱动在测试 classpath 可切换，不需要外部服务。使用方入口是 Spring XML 命名空间 `http://www.jstarcraft.com/core/storage/mybatis`：元素 `mybatis:configuration`（属性 `template` 引用 `SqlSessionTemplate`，内嵌 `mybatis:scan` 的 `mybatis:package`/`mybatis:class`）经 `MyBatisXmlParser` 生成 `MyBatisAccessorFactory`（FactoryBean），分页功能要求 SqlSessionFactory 已配置 MyBatis-Plus 分页插件（见测试用 `MyBatisAccessorTestCase-context.xml`）。
