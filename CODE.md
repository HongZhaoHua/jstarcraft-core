# jstarcraft-core 编码规范

> 编码阶段开工前阅读。只写项目里实际一致、或已经决定要遵循的写法；旧代码不一致的地方登记在文末的“现状偏差”。与设计有关的内容放 [DESIGN.md](DESIGN.md)。

## 1. 命名

**包**

- 子项目的根包是 `com.jstarcraft.core.<模块>`，例如 `cache`、`codec`、`storage.hibernate`、`resource.format`。
- 公共子包名固定：`annotation` 放注解，`exception` 放异常，`schema` 放 Spring XML 装配类。实现子包按后端、格式或语言命名，全小写。
- `common` 里一个业务领域一个子包，例如 `common.instant`、`common.selection`；跨领域的静态工具类集中在 `com.jstarcraft.core.utility`。
- 测试类与被测类同包，放在 `src/test/java`。

**类**

用后缀表明角色。下表是主代码里已有的用法，括号内是文件数。

| 后缀 | 用在哪 | 例子 |
|---|---|---|
| `Accessor`（13） | 数据访问入口，或注入访问器的注解 | `StorageAccessor`、`HibernateAccessor`、`@ResourceAccessor` |
| `Definition`（13） | 对一个类型的静态描述 | `CodecDefinition`、`CommandDefinition`、`TransactionDefinition` |
| `Metadata`（8） | 存储层的元信息 | `StorageMetadata`、`LuceneMetadata` |
| `Manager`（41） | 管理一组资源或组件 | `BerkeleyManager`、`ResourceManager`、`TransactionManager` |
| `Strategy`（20） | 可替换的策略 | `TransienceStrategy`、`RouteStrategy`、`LockableStrategy` |
| `Factory`（16） | 创建对象，含 Spring 的 `FactoryBean` | `IdentityFactory`、`CacheServiceFactory` |
| `Converter`（83） | 两种表示之间的转换 | codec 各格式的 `XxxConverter`、lucene 的 `IndexConverter` |
| `Codec`（14） | 编解码器 | `JsonContentCodec` |
| `Adapter`（13） | 适配第三方或外部资源 | `XlsxFormatAdapter`、`ZipPathAdapter` |
| `Channel`（16） | 事件通道 | `KafkaEventChannel` |
| `Selector`（14） | 选择器 | `JsoupCssSelector` |
| `Utility`（20） | 静态工具类 | `StringUtility`、`JsonUtility` |
| `Exception`（39） | 异常 | `CodecException` |
| `XmlHandler`、`XmlParser` | Spring XML 命名空间的处理器与解析器 | `CacheXmlHandler`、`CacheXmlParser` |

每个子项目内部按“前缀是后端、格式或语言，后缀是角色”组合：`<后端>Accessor` 与 `<后端>Metadata`、`<格式>ContentCodec`、`<后端>EventChannel`、`<后端>TransactionManager`、`<语言>Expression` 与 `<语言>Function`、`<格式>FormatAdapter`、`<来源>PathAdapter`。

**方法**

- 取值方法叫 `getXxx()`。
- 不可变对象的静态工厂叫 `instanceOf`，主代码有 16 个文件这样写，没有 `valueOf` 形式的工厂。
- 成组的动作用同一组动词。例如 `StreamManager` 里是 `saveResource`、`waiveResource`、`haveResource`、`retrieveResource`、`iterateResources`。
- `equals` 里比较的两个对象叫 `left`、`right` 或 `this`、`that`。

**测试类**

- 用例：`<被测类>TestCase`，共 173 个。抽象基类也用这个后缀，例如 `ContentCodecTestCase`。
- 套件：`<主题>TestSuite`，共 27 个，聚合一个主题下的用例。
- 夹具：`MockXxx`，共 52 个，例如 `MockObject`、`MockEnumeration`、`MockUnicastEvent`。模型类直接用领域名，例如 `Person`、`Player`。

## 2. 代码风格

- 缩进 4 个空格，不用 Tab。638 个主代码文件里 612 个如此。
- 左大括号不换行，类、方法、控制语句都是这样。
- 源文件是 UTF-8，不带 BOM。638 个主代码文件全部如此。
- 字段的注释用单行 `/** 中文 */`。有关联的字段连排，组与组之间空一行，见 `CacheService`。
- 泛型：类型参数用不带类型实参的 `Comparable`、`Class` 时，在类或方法上标 `@SuppressWarnings("rawtypes")`，现有 9 处；集合的未检查转换标 `@SuppressWarnings("unchecked")`，现有 16 处。
- 集合处理用显式的 `for` 循环。主代码里 `stream()` 只出现在 3 个文件、`Optional` 1 个文件；lambda 用在回调位置，27 个文件。
- 现有文件大量带行尾空白（557 个文件），没有统一清理。改代码时只改需要改的行，不要顺手清理。

## 3. 常用类型与工具

先找现成的工具，不另写一套。各类的职责见 `com.jstarcraft.core.utility` 和 `common` 各模块的 `MODULE.md`。

| 需要 | 用什么 |
|---|---|
| 字符串判空、截取 | `StringUtility`，它继承了 commons-lang3 的 `StringUtils` |
| 带 `{}` 占位的消息 | `StringUtility.format(template, args...)` |
| JSON | `JsonUtility`：`string2Object`、`object2String`、`string2Json`、`json2String` |
| XML | `XmlUtility`：`marshal`、`unmarshal`、`escapeXml11` |
| YAML、CSV | `YamlUtility`、`CsvUtility` |
| 类型与字符串互转 | `TypeUtility`：`string2Type`、`type2String`、`refineType` |
| 反射取字段、方法、实例 | `ReflectionUtility`：`findFields`、`findMethods`、`getField`、`getMethod`、`getInstance` |
| 类型转换 | `ConversionUtility.convert`、`NumberUtility.convert` |
| 哈希 | `HashUtility`，方法按算法命名，例如 `murmur2NumberHash32` |
| 随机 | `RandomUtility`：`randomInteger`、`randomString`、`shuffle` 等 |
| 加密、摘要、编码 | `SecurityUtility`：`encryptAes`、`signatureMd5`、`encodeBase64`、`byte2Hex` 等 |
| 键值对、原子浮点数 | `KeyValue`、`AtomicDouble`、`AtomicFloat` 及它们的数组 |
| 时间点 | `java.time.Instant`；历法（阴历、节气等）用 `common.instant` 包 |
| 高性能集合 | fastutil 的特化容器，例如 `Object2IntOpenHashMap` |
| 日志 | SLF4J，见第 4 节 |

## 4. 日志与注释

**日志**

- 用 SLF4J：`org.slf4j.Logger` 和 `org.slf4j.LoggerFactory`，主代码 89 个文件如此。不直接用 Log4j2 的 API，`monitor.trace.Log4Java2Storage` 这类实现日志 Appender 的类除外。
- 声明成静态常量，用类名取 logger。89 个文件里 82 个是静态字段，86 处用 `getLogger(Xxx.class)`：

```java
private static final Logger LOGGER = LoggerFactory.getLogger(CacheService.class);
```

- 记录异常时把异常对象作为最后一个参数：`logger.error(message, exception)`，见 `TransactionManager`。
- 不用 `System.out`、`System.err`、`printStackTrace()` 输出。

**注释**

- 注释写中文。主代码 638 个文件里 563 个含中文注释。
- 每个类型上方写 Javadoc：第一行一句话说明它是什么，空一行，`@author Birdy`。现在有 528 个文件带 `@author`。

```java
/**
 * 缓存服务
 * 
 * @author Birdy
 */
```

- 公开方法上方写 Javadoc：一句话说明，`@param`、`@return` 只列名字。

```java
/**
 * 获取指定的实体缓存管理器
 * 
 * @param cacheClass
 * @return
 */
```

- 字段用单行注释：`/** 实体缓存管理器 */`。
- 行内注释写在被说明代码的上一行，用 `//`，例如 `// 异常回滚`。
- 留待以后处理的事项写成 `// TODO` 加中文说明，例如 `// TODO 处理null`。主代码有 81 个文件带这类标记。
- 不写 license 头，不写 `package-info.java`。

## 5. 测试

- 用 JUnit 4：`org.junit.Test`、`org.junit.Assert`、hamcrest 的 `CoreMatchers`。不使用 JUnit 5，不使用 Mockito。
- 命名见第 1 节。Spring 上下文文件命名为 `<用例名>-context.xml`，放在 `src/test/resources` 下与用例相同的包路径里。
- 一套契约有多种实现时，抽象基类写用例，每种实现一个子类只提供被测对象，再由套件聚合：

```java
@RunWith(Suite.class)
@SuiteClasses({ CodecDefinitionTestCase.class, JsonContentCodecTestCase.class })
public class CodecTestSuite {

}
```

- 被测对象的依赖在测试里直接构造或由 Spring 上下文装配，不用 mock 框架。
- 外部中间件用 test 作用域的内嵌实现，例如 kafka-junit4、embedded-redis；关系型数据库用 H2。
- 跑法：仓库根目录执行 `mvn -pl <子项目相对路径> -am test -Dtest=<用例或套件> -DfailIfNoTests=false`。已验证可用：`mvn -pl jstarcraft-core-codec -am test -Dtest=CodecDefinitionTestCase -DfailIfNoTests=false`。

## 6. 构建与提交

- 环境：JDK 8、Maven 3.6.3。`common` 依赖 system 作用域的 `jdk.tools`（`${JAVA_HOME}/lib/tools.jar`），这个文件只有 JDK 8 有，所以要用 JDK 8 构建。
- 全量编译：仓库根目录执行 `mvn -o -B test-compile`。2026-12-14 验证通过，约 1 分钟。`-o` 表示离线，依赖已缓存时可用。
- 只构建一个子项目：`mvn -pl <子项目相对路径> -am <目标>`。在 `jstarcraft-core-storage` 或 `jstarcraft-core-resource` 目录下直接执行 Maven，会构建聚合器和它的全部嵌套子项目。
- 版本：所有工程固定为 `1.0`，不带 `SNAPSHOT`。父坐标是 `com.jstarcraft:jstarcraft-core:1.0`。
- 分支：`develop`。本地提交直接在 `develop` 上做，并定期快进合并上游 `HongZhaoHua/jstarcraft-core` 的 `develop`。
- 提交信息：中文短语，说明这次做了什么，句末加半角句点。例如「升级Jackson依赖.」「重构验证码生成.」「支持获取索引.」。
- 忽略规则：根 `.gitignore` 只忽略 `/.project` 和 `/.gitignore`；各子项目的 `.gitignore` 忽略 `/target/` 和 Eclipse 的配置文件。

## 7. 注意事项

- **`src/main/java` 里的 `.txt`、`.md` 是作者的笔记，不是代码。**
  - 现象：各包目录下有 `<主题>.txt`，例如 `codec/codec.txt`、`storage/database.txt`、`lucene/lucene.md`，内容是设计约束、待办和参考链接。
  - 原因：作者把笔记和代码放在一个目录。它们不在 `src/main/resources` 下，不会被打进 jar。
  - 做法：动一个包之前读它的笔记，里面有约束，例如 `codec.txt` 写明类型必须有无参构造器。不要删除或移动这些文件。一个包只有笔记、没有 Java 文件，表示功能尚未实现。
  - 笔记会过时，以代码为准。例如 `lucene.md` 教程用的 `@SearchIndex`、`@SearchSort`、`@SearchStore` 和子项目 `jstarcraft-core-orm` 在仓库里都已不存在，现行的注解是 `LuceneIndex`、`LuceneSort`、`LuceneStore`。
  - 依据：源码目录清单；全仓库搜索这四个名字的结果。
- **不要手改生成代码，要改就改语法文件再重新生成。**
  - `common.reflection` 包里的 `TypeLexer`、`TypeParser`、`TypeBaseListener`、`TypeBaseVisitor`、`TypeListener`、`TypeVisitor` 由 ANTLR 根据 `src/main/resources/antlr/Type.g4` 生成，文件头写着 `Generated from Type.g4 by ANTLR 4.8`。
  - `codec` 测试包里的 `ThriftSimpleObject`、`ThriftComplexObject`、`ThriftMatrix`、`ThriftEnumeration` 由 Thrift 编译器根据 `src/test/resources/com/jstarcraft/core/codec/thrift/mock.thrift` 生成，文件头写着 `Autogenerated by Thrift Compiler (0.13.0)`。
  - 根 `pom.xml` 没有配置生成插件，这些文件是在仓库外生成后提交进来的。依据：文件头和根 `pom.xml`。
- **编译日志里的中文告警显示成问号，不是编译错误。**
  - 现象：这台机器上 javac 的告警形如 `?Щ????????????????????? API??`。
  - 原因：平台编码是 GBK，源码是 UTF-8，控制台解码不一致。
  - 做法：看 `BUILD SUCCESS` 或 `BUILD FAILURE` 判断结果。
  - 依据：2026-12-14 的 `mvn -o -B test-compile` 日志。
- **跑测试会在子项目目录里留下未跟踪的产物。**
  - 现象：`CodecDefinitionTestCase` 运行后，`jstarcraft-core-codec` 下多出 `codec/definition` 文件；io 的用例运行后，`jstarcraft-core-io` 下多出 `disk/`、`hdfs/` 目录。
  - 原因：测试用相对路径写文件，而 Maven 的工作目录就是子项目目录。
  - 做法：这些产物不在 `.gitignore` 里，提交前不要把它们加进去，可以删除。
  - 依据：`CodecDefinitionTestCase` 第 28 行 `new File("codec/definition")`；`DiskStreamManagerTestCase` 用 `new DiskStreamManager("disk")`；`HdfsStreamManagerTestCase` 用 `new HdfsStreamManager(system, "hdfs")`。

## 8. 本项目接受的写法

扫描坏味道时排除下面这些写法。接受原因是依据代码现状归纳的，作者可以修改或删除。

- **工具类继承第三方工具类。** 8 个 `XxxUtility` 直接继承 commons-lang3、commons-io、commons-beanutils 的工具类，例如 `StringUtility extends StringUtils`、`IoUtility extends IOUtils`、`PropertyUtility extends PropertyUtils`。接受原因：调用方从一个入口就能用到两边的静态方法，全仓库一致。
- **泛型参数用原始类型。** `IdentityObject<K extends Comparable>` 和 `StorageAccessor` 的方法签名用不带类型实参的 `Comparable`、`Class`。接受原因：这是全仓库沿用的契约签名，补齐类型实参会波及所有实现和调用方。
- **方法 Javadoc 的 `@param`、`@return` 不写说明。** 接受原因：既有风格，方法上方的一句话已经说明了用途。
- **用 `// TODO` 记录待办。** 接受原因：作者用它标记未完成的事项，81 个文件里有。新写的 TODO 要写清要做什么。
- **不写 license 头，不写 `package-info.java`。** 接受原因：仓库里一个都没有，补写会产生大量与功能无关的改动。

## 9. 现状偏差

新代码按上面的规范写，下表这些旧代码不要模仿。

| 现状 | 位置 | 应当遵循 |
|---|---|---|
| 用 Tab 缩进，15 个文件 | 手写的 9 个：`common.utility.PressUtility`，`cache.persistence` 的 `PromptPersistenceManager`、`QueuePersistenceManager`、`SchedulePersistenceManager`，`storage.StorageCondition`，`storage.berkeley.BerkeleyManager`，`storage.mongo.MongoAccessor`，`storage.mybatis.MyBatisAccessor`，`storage.neo4j.Neo4jAccessor`。生成的 6 个：`common.reflection` 的 `TypeLexer` 等 | 4 个空格 |
| 日志字段名不统一 | 静态字段里叫 `LOGGER` 的 51 个文件，叫 `logger` 的 31 个文件 | 同一个包里跟随已有写法；包里没有先例时用 `LOGGER` |
| 换行符混用 | 主代码 70 个文件是 LF：`codec` 31、`common` 34、`communication` 1、`io` 1、`storage-api` 1、`storage-hibernate` 2。其余 568 个是 CRLF | 改文件时保持它原有的换行符，不做整文件转换 |
| 用 `exception.printStackTrace()` 代替日志 | `AvroContentCodec` 第 91、103 行，`QmqEventChannel` 第 208 行，`RabbitEventChannel` 第 158 行，`ElasticsearchAccessor` 第 85 行 | `logger.error(message, exception)` |
| Javadoc 的语言混用 | 类 Javadoc 首行是中文的约 409 个文件，是英文的约 193 个。`event`、`script`、`transaction` 里英文居多，`storage` 约四成是英文 | 中文 |
| 接口方法上写了多余的 `public` | `StreamManager`、`Lockable`、`PropertyAccessor`、`Topic` | 接口方法不写 `public` |
| 首个类型前没有 Javadoc | 约 77 个主代码文件，按文本匹配统计，例如 `StorageCondition`、`ApiData` | 每个类型上方写 Javadoc |
| 没有 `@author` | 110 个主代码文件 | 新文件写 `@author Birdy`。别人的署名不要改，现有 `Yue Zhen Wei` 17 处、`Henser` 1 处、`Huang Hong Fei` 1 处 |
| 拼写错误已在名字里 | `codec.exception.CodecConvertionException`；`StorageCondition.equals` 里的局部变量 `taht`；`@author Bridy` 2 处 | 新代码不要照抄。`CodecConvertionException` 是公开类名，不要顺手改 |
| 测试类名不合惯例 | `io.git.GitLocalStreamManagerTest` | `XxxTestCase` |
