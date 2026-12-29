# jstarcraft-core-storage-gremlin（PROJECT.md）

> 动这个子项目之前阅读。只写长期稳定的内容：子项目的定位、结构、依赖。类的职责放各模块的 MODULE.md，未处置的问题放各模块的 ISSUES.md。

## 1. 定位

为 Gremlin/TinkerPop 图库预留的图型存储子项目。目前没有主代码，尚未提供 `StorageAccessor` 实现；仓库内只有一个探测性测试用例，验证 JanusGraph 内存图与 TinkerGraph/Gremlin Server 的基本用法。

## 2. 结构

`src/main/java` 下没有任何 Java 文件；生效内容只有测试 `com.jstarcraft.core.storage.gremlin.GremlinTestCase`。聚合器基目录下的 `src/` 是不参与构建的旧副本。该子项目没有 MODULE.md（没有主代码包可写契约）。

## 3. 依赖

- 项目内：`jstarcraft-core-storage-api`。
- 外部：gremlin-driver 3.4.8（compile 作用域）；janusgraph-inmemory 0.5.2 与 tinkergraph-gremlin 3.4.8 为 optional 依赖，使用对应功能时由使用方自行引入（测试代码直接使用了这两个库）。版本管理在聚合器 `jstarcraft-core-storage/pom.xml`。
- 测试：junit 4.13.1、spring-test、log4j2 桥接器。
- 被谁依赖：仓库内没有其它子项目依赖本子项目（已核对全部 pom.xml）。

## 4. 构建与运行

- Maven 坐标：`com.jstarcraft:jstarcraft-core-storage-gremlin:1.0`。
- 单独构建：仓库根目录执行 `mvn -pl jstarcraft-core-storage/jstarcraft-core-storage-gremlin -am <目标>`。
- 运行测试：`GremlinTestCase.testJanusGraph` 纯内嵌运行，用 `JanusGraphFactory` 打开 `storage.backend=inmemory` 的图，经 `IDManager` 建 1000 个顶点并验证 id 转换；`GremlinTestCase.testTinkerGraph` 先用 `TinkerFactory.createModern()` 打开内存 modern 示例图验证 6 个顶点，再连接 `localhost:8182` 的 Gremlin Server 提交 `g.V().count()`——该用例需要本机先启动 Gremlin Server（测试注释给出的启动方式：`gremlin-server.sh conf/gremlin-server-modern.yaml`）。
- 对外入口：暂无（无主代码）。
