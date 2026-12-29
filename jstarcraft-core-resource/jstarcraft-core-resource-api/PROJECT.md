# jstarcraft-core-resource-api（PROJECT.md）

> 动这个子项目之前阅读。只写长期稳定的内容：子项目的定位、结构、依赖。类的职责放各模块的 MODULE.md，未处置的问题放各模块的 ISSUES.md。

## 1. 定位

静态配置资源管理的核心 API 子项目，定义资源仓储、管理器、注解、路径读取与格式解析扩展点，以及 Spring XML 自定义命名空间装配机制。隶属于聚合器 [jstarcraft-core-resource](../PROJECT.md)。

## 2. 结构

- `com.jstarcraft.core.resource`：仓储 `ResourceStorage`、管理器 `ResourceManager`、监控器 `ResourceMonitor`，契约见 [MODULE.md](src/main/java/com/jstarcraft/core/resource/MODULE.md)。
- `com.jstarcraft.core.resource.annotation`：`@ResourceConfiguration`、`@ResourceId`、`@ResourceIndex`、`@ResourceAccessor`。
- `com.jstarcraft.core.resource.definition`：`PropertyAccessor`、`FieldAccessor`、`MethodAccessor`、`FormatDefinition`。
- `com.jstarcraft.core.resource.exception`：模块运行时异常根类 `StorageException`。
- `com.jstarcraft.core.resource.format`：`FormatAdapter` 接口（各格式实现拆分在 6 个格式子项目同包下）；另含 `hocon.txt`、`properties.txt`、`toml.txt`、`yaml.txt` 笔记。
- `com.jstarcraft.core.resource.path`：`PathAdapter` 及 `ClassPathAdapter`、`HttpPathAdapter`、`IoPathAdapter`、`ZipPathAdapter`。
- `com.jstarcraft.core.resource.schema`：Spring XML 解析与注入处理器（`ResourceXmlHandler`、`ResourceXmlParser`、`ResourceStorageFactory`、`ResourceAccessorProcessor`）。

## 3. 依赖

- 项目内依赖：`com.jstarcraft:jstarcraft-core-io:1.0`（传递引入 `jstarcraft-core-common:1.0` 及 `spring-context:5.3.13` 等）。
- 外部 optional 依赖：`org.springframework:spring-web:5.3.13`、`org.springframework:spring-webflux:5.3.13`（使用 `HttpPathAdapter` 时由使用方自行引入）。
- 测试依赖：`junit:4.13.1`、`org.springframework:spring-test:5.3.13`、`log4j-slf4j-impl:2.18.0`、`log4j-jcl:2.18.0`。
- 被谁依赖：`jstarcraft-core-resource-csv`、`-excel`、`-json`、`-property`、`-xml`、`-yaml`。

## 4. 构建与运行

- Maven 坐标：`com.jstarcraft:jstarcraft-core-resource-api:1.0`（`packaging=jar`）。
- 单独构建：仓库根目录执行 `mvn -pl jstarcraft-core-resource/jstarcraft-core-resource-api -am test-compile`。
- 运行测试：JUnit 4 + Spring Test，无需外部中间件。本子项目只有一个用例 `ResourceAccessorTestCase`，它目前无法单独通过：`ResourceAccessorTestCase-context.xml` 引用的 `XlsxFormatAdapter` 在 `jstarcraft-core-resource-excel` 里，而本子项目不依赖那个子项目（2026-12-14 实测，报 `ClassNotFoundException`）。
- 对外入口：Spring XML 命名空间 `http://www.jstarcraft.com/core/resource`（XSD 位于 `com/jstarcraft/core/resource/schema/resource.xsd`）或 `ResourceStorage.instanceOf(...)`。
