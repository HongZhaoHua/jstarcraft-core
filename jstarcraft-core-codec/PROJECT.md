# jstarcraft-core-codec（PROJECT.md）

> 动这个子项目之前阅读。只写长期稳定的内容：子项目的定位、结构、依赖。类的职责放各模块的 MODULE.md，未处置的问题放各模块的 ISSUES.md。

## 1. 定位

JStarCraft Core 的消息编解码子项目：以 `ContentCodec` 为统一入口、`CodecDefinition` 为类型登记簿，在 Java 对象与 12 种序列化格式之间互转。`communication` 的命令派发、`event` 的各事件通道用它编码消息，`storage` 的 lucene 实现用它登记实体类型。

## 2. 结构

代码在单一 jar 内，顶层包 `com.jstarcraft.core.codec`，契约细节见 [MODULE.md](src/main/java/com/jstarcraft/core/codec/MODULE.md)：

- 根包：`ContentCodec` 接口，各格式的统一入口。
- `annotation`：`ProtocolConfiguration`、`ExcludeProperty`、`IncludeProperty`，控制属性收集。
- `specification`：协议定义模型 `CodecDefinition`、`ClassDefinition`、`PropertyDefinition` 与类型匹配器 `ClassMatcher`。
- `exception`：异常根类 `CodecException` 及 `CodecConvertionException`、`CodecDefinitionException`。
- 格式实现包各含一个 `XxxContentCodec`：`avro`、`cbor`、`csv`、`hessian`、`ion`、`json`、`kryo`、`msgpack`、`standard`（自研二进制协议）、`thrift`、`xml`、`yaml`；其中 avro、csv、hessian、standard、thrift 带配套的 Converter 体系。
- 仅有笔记、暂无代码的格式包：`bson`、`hocon`、`properties`、`protobuf`、`rdf`、`smile`、`toml`，各含一个参考链接笔记。

## 3. 依赖

- 项目内：compile 依赖 `jstarcraft-core-common`；jackson-databind、jackson-datatype-jsr310、commons-csv、fastutil 等经它传递提供。
- 外部：pom 中全部标记 `<optional>true</optional>`，版本由根 pom 的 `dependencyManagement` 管理，使用对应格式时由使用方自行引入：avro 1.10.0、jackson-dataformat-avro/cbor/ion/msgpack/protobuf/toml/xml/yaml 2.13.3、bson4jackson 2.11.0、hessian 4.0.63、kryo 4.0.2、protobuf-java 3.13.0、libthrift 0.14.0、xstream 1.4.19。
- 被依赖：`storage-api`、`communication`、`event`（compile）。

## 4. 构建与运行

- Maven 坐标 `com.jstarcraft:jstarcraft-core-codec:1.0`，属于仓库根 reactor 的顶层 jar 子项目；单独构建用仓库根目录 `mvn -pl jstarcraft-core-codec -am <目标>`。
- 已验证命令：`mvn -pl jstarcraft-core-codec -am test -Dtest=CodecDefinitionTestCase -DfailIfNoTests=false`。
- 测试：`CodecTestSuite`（`@RunWith(Suite.class)`）聚合 `CodecDefinitionTestCase`、`ClassMatcherTestCase` 与 12 个格式的 `XxxContentCodecTestCase`；后者继承抽象基类 `ContentCodecTestCase`，全部格式走同一套编码-解码-断言用例（testArray、testComplex、testNumber 等）。跑全部格式需要对应格式的 optional 库在 classpath。
- thrift 测试包的 `ThriftComplexObject`、`ThriftMatrix`、`ThriftSimpleObject`、`ThriftEnumeration` 由 `src/test/resources/com/jstarcraft/core/codec/thrift/mock.thrift` 经 Thrift 编译器生成。
- 使用入口：构造 `CodecDefinition.instanceOf(types)` 得到协议定义，再交给所选格式的 `XxxContentCodec` 构造器；装配为纯构造器方式，子项目没有 src/main/resources，不使用 Spring XML。
