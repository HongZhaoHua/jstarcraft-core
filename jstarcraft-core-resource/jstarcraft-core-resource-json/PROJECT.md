# jstarcraft-core-resource-json（PROJECT.md）

> 动这个子项目之前阅读。只写长期稳定的内容：子项目的定位、结构、依赖。类的职责放各模块的 MODULE.md，未处置的问题放各模块的 ISSUES.md。

## 1. 定位

JSON 格式静态资源适配器子项目，为 `jstarcraft-core-resource-api` 提供 JSON 数组文件的反序列化能力。隶属于聚合器 [jstarcraft-core-resource](../PROJECT.md)。

## 2. 结构

- `com.jstarcraft.core.resource.format`：仅包含 `JsonFormatAdapter`，契约见 [MODULE.md](src/main/java/com/jstarcraft/core/resource/format/MODULE.md)（与聚合器下其他子项目共享此包）。

## 3. 依赖

- 项目内依赖：`com.jstarcraft:jstarcraft-core-resource-api:1.0`（经 `jstarcraft-core-io` → `jstarcraft-core-common` 传递引入 `jackson-databind:2.13.3`、`jackson-datatype-jsr310:2.13.3` 及 `JsonUtility`、`TypeUtility`）。
- 外部直接依赖：无。
- 测试依赖：`junit:4.13.1`、`org.springframework:spring-test:5.3.13`、`log4j-slf4j-impl:2.18.0`、`log4j-jcl:2.18.0`。
- 被谁依赖：无。

## 4. 构建与运行

- Maven 坐标：`com.jstarcraft:jstarcraft-core-resource-json:1.0`（`packaging=jar`）。
- 单独构建：仓库根目录执行 `mvn -pl jstarcraft-core-resource/jstarcraft-core-resource-json -am test-compile`。
- 运行测试：JUnit 4 + Spring Test，无需外部服务；`JsonFormatAdapterTestCase.testLoad` 通过 JDK `WatchService` 临时覆写测试 classpath 下的 `JsonPerson.json` 验证热重载并在 `finally` 中恢复。
- 对外入口：将 `JsonFormatAdapter` 配置为 `<resource:configuration>` 的 `format` Bean 或传入 `ResourceStorage.instanceOf(...)`。
