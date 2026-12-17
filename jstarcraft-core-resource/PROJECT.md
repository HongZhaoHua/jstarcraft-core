# jstarcraft-core-resource（PROJECT.md）

> 动这个模块之前阅读。只写长期稳定的内容：模块的定位、结构、依赖。类的职责放各个包的 MODULE.md，未处置的问题放 ISSUES.md。

## 1. 定位

静态配置资源管理聚合模块（`packaging=pom`），为 JStarCraft Core 提供从多种路径按多种文件格式装载配置对象、建立主键与索引、并在 Spring 中按注解自动注入与热更新的能力。聚合器本身不含生效源码，统一组织 7 个嵌套模块及其共享依赖版本。

## 2. 结构

- [jstarcraft-core-resource-api](jstarcraft-core-resource-api/PROJECT.md)：核心仓储、管理器、监控器、注解、路径适配器与 Spring XML 装配。
- [jstarcraft-core-resource-csv](jstarcraft-core-resource-csv/PROJECT.md)：基于 EasyExcel 的 CSV 格式适配器与单元格 JSON 转换器。
- [jstarcraft-core-resource-excel](jstarcraft-core-resource-excel/PROJECT.md)：基于 EasyExcel 与 Apache POI SAX 的 XLS/XLSX 格式适配器。
- [jstarcraft-core-resource-json](jstarcraft-core-resource-json/PROJECT.md)：基于 Jackson `JsonMapper` 的 JSON 格式适配器。
- [jstarcraft-core-resource-property](jstarcraft-core-resource-property/PROJECT.md)：基于 `java.util.Properties` 与反射的 Properties 格式适配器。
- [jstarcraft-core-resource-xml](jstarcraft-core-resource-xml/PROJECT.md)：基于 JAXB 与 `XmlUtility.Wrapper` 的 XML 格式适配器。
- [jstarcraft-core-resource-yaml](jstarcraft-core-resource-yaml/PROJECT.md)：基于 Jackson `YAMLMapper` 的 YAML 格式适配器。

`com.jstarcraft.core.resource.format` 包拆分在全部 7 个 jar 中：`api` 仅含 `FormatAdapter` 接口，其余 6 个模块分别提供各格式实现类。本聚合器目录下的 `src/` 目录不参与 Maven 构建，为历史搬迁残留副本；`resource.md` 为作者文档草稿。

## 3. 依赖

- 聚合器 `dependencyManagement` 管理：`com.jstarcraft:jstarcraft-core-io:1.0`、`org.apache.poi:poi:4.1.2`、`org.apache.poi:poi-ooxml:4.1.2`、`com.alibaba:easyexcel:3.1.1`；其余第三方依赖版本继承自根 `pom.xml`。
- 项目内依赖关系：`resource-api` 依赖 `jstarcraft-core-io`，6 个格式模块仅在项目内依赖 `resource-api`。
- 被谁依赖：仓库内无其他顶层模块依赖 `jstarcraft-core-resource` 及其子模块。

## 4. 构建与运行

- Maven 坐标：`com.jstarcraft:jstarcraft-core-resource:1.0`（`packaging=pom`）。
- 构建命令：在 `jstarcraft-core-resource` 目录执行 Maven 会构建聚合器及全部 7 个嵌套模块；在仓库根目录单独构建子模块使用 `mvn -pl jstarcraft-core-resource/<模块名> -am <目标>`。
- 对外入口：Spring XML 命名空间 `http://www.jstarcraft.com/core/resource`（`<resource:configuration>`）或静态工厂 `ResourceStorage.instanceOf(...)`。
