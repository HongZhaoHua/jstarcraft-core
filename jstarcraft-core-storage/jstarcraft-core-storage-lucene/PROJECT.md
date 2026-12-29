# jstarcraft-core-storage-lucene（PROJECT.md）

> 动这个子项目之前阅读。只写长期稳定的内容：子项目的定位、结构、依赖。类的职责放各模块的 MODULE.md，未处置的问题放各模块的 ISSUES.md。

## 1. 定位

基于内嵌 Apache Lucene 的文档型存储子项目：把带注解的实体对象自动转换为 Lucene `Document`，提供索引、检索、排序、分页与近实时更新，实现 jstarcraft-core-storage-api 的 `StorageAccessor` 契约。索引由本进程内的 `LuceneEngine` 管理（内存瞬时段 + 磁盘持久段），不依赖外部服务。

## 2. 结构

生效代码只有本子项目自己的 `src`（聚合器基目录下的 `src/` 是不参与构建的旧副本）。包划分如下：

- `com.jstarcraft.core.storage.lucene`：访问器、引擎、元数据与两个段管理器，核心契约见 [MODULE.md](src/main/java/com/jstarcraft/core/storage/lucene/MODULE.md)。
- `com.jstarcraft.core.storage.lucene.annotation`：实体注解 `LuceneConfiguration`、`LuceneIndex`、`LuceneSort`、`LuceneStore`、`LuceneTerm`。
- `com.jstarcraft.core.storage.lucene.converter`：id/index/sort/store 四类转换器接口与分发上下文 `LuceneContext`；`id`、`index`、`sort`、`store` 子包放具体实现。
- `com.jstarcraft.core.storage.lucene.schema`：Spring XML 命名空间装配（`LuceneXmlHandler`、`LuceneXmlParser`、`LuceneAccessorFactory`）。

包内 `lucene.md`、`lucene.txt`、`search.txt` 是作者收集的参考链接笔记，无独立代码。

## 3. 依赖

- 项目内：`jstarcraft-core-storage-api`（`StorageAccessor` 等契约；codec、common 经它传递，`LuceneContext` 直接使用 codec 子项目的 `CodecDefinition`/`Specification`）。
- 外部：lucene-core、lucene-codecs、lucene-analyzers-common、lucene-queryparser、lucene-highlighter、lucene-suggest，均为 8.6.2（版本管理在聚合器 `jstarcraft-core-storage/pom.xml`）。
- 被谁依赖：仓库内没有其它子项目依赖本子项目（已核对全部 pom.xml）。

## 4. 构建与运行

- Maven 坐标：`com.jstarcraft:jstarcraft-core-storage-lucene:1.0`。
- 单独构建：仓库根目录执行 `mvn -pl jstarcraft-core-storage/jstarcraft-core-storage-lucene -am <目标>`。
- 测试纯内嵌运行：`LuceneEngineTestCase` 使用内存目录与本地目录 `./lucene`；`LuceneAccessorTestCase` 等经 Spring 上下文（`LuceneAccessorTestCase-context.xml` + 测试侧 `LuceneAccessorConfigurer`）装配，不需要外部服务。
- 对外入口：使用方的操作入口是 `LuceneAccessor`（构造参数为实体类集合、`IdConverter`、`LuceneEngine`）；Spring XML 命名空间 `http://www.jstarcraft.com/core/storage/lucene`，根元素 `<lucene:configuration>`（属性 `converter`、`engine`，子元素 `<scan>` 下的 `<package>`/`<class>`），经 `META-INF/spring.handlers`、`spring.schemas` 注册，实体类需标注 `@LuceneConfiguration`。
