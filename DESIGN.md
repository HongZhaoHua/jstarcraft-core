# jstarcraft-core 设计规范

> 设计阶段开工前阅读。只写项目里实际一致、或已经决定要遵循的设计约定；旧代码不一致的地方登记在 [CODE.md](CODE.md) 的“现状偏差”。与写法有关的内容放 CODE.md。

## 1. 技术栈与模块结构

**技术栈**（版本以根 `pom.xml` 的 `dependencyManagement` 为准）

- Java，编译级别 1.8（`maven-compiler-plugin` 3.8.0，`source`、`target` 都是 1.8），源码编码 UTF-8。
- Maven 父工程加子项目的结构，所有工程的坐标是 `com.jstarcraft:<artifactId>:1.0`，版本固定为 `1.0`。
- Spring 5.3.13，只用容器、AOP、XML 命名空间扩展和测试支持，没有引入 Spring Boot。
- SLF4J 1.7.26 做日志门面，测试时桥接到 Log4j2 2.18.0；Jackson 2.13.3 处理 JSON；Netty 4.1.44.Final 做通讯；JUnit 4.13.1 做测试。

**子项目结构**（以 Maven reactor 为准，共 28 个工程）

| 子项目 | 做什么 | 依赖的内部子项目 |
|---|---|---|
| `common` | 通用能力：类型反射、历法、哈希、标识、锁、类型转换、选择器、配置、工具类 | 无 |
| `codec` | 按 `Type` 在对象与各种格式之间编解码 | `common` |
| `storage`（聚合器，无代码） | 统一的存储访问抽象与各后端实现 | 见下面两行 |
| `storage-api` | `StorageAccessor`、`StorageMetadata` 等契约 | `codec`、`common` |
| `storage-{berkeley,elasticsearch,gremlin,hibernate,lucene,mongo,mybatis,neo4j}` | 各后端的访问器与元信息 | `storage-api` |
| `cache` | 实体缓存与区域缓存 | `storage-api` |
| `communication` | 基于 Netty 的 TCP、UDP 命令调用 | `codec` |
| `event` | 队列与主题两种模式的事件通道，以及各消息中间件的实现 | `codec` |
| `io` | 流资源的存取 | `common` |
| `monitor` | 路由与追踪 | `common` |
| `resource`（聚合器，无代码） | 资源加载与格式适配 | 见下面两行 |
| `resource-api` | `ResourceManager` 等契约 | `io` |
| `resource-{csv,excel,json,property,xml,yaml}` | 各格式的适配器 | `resource-api` |
| `script` | 表达式求值与脚本函数 | `common` |
| `transaction` | 分布式锁：加锁、执行任务、失败回滚、解锁 | `storage-hibernate`、`storage-mongo` |

**依赖方向**

- 只能依赖上表“依赖的内部子项目”一列里的子项目。`common` 不依赖任何内部子项目，`codec` 只依赖 `common`，各实现子项目只依赖自己的契约子项目。新增子项目或改 pom 时保持这个方向。
- 公共的第三方版本管理在根 `pom.xml`；`storage`、`resource` 两个聚合器各自管理自己嵌套子项目用到的第三方版本，根 pom 不管这些。

**不参与构建的目录**

下面这些目录被 git 跟踪，但不被任何 pom 引用，是搬迁后留下的旧副本或占位目录，不属于子项目结构，不要读写：

- `jstarcraft-core-event/jstarcraft-core-event-*`（16 个）。event 的生效代码在 `jstarcraft-core-event/src`。
- `jstarcraft-core-resource/src`、`jstarcraft-core-storage/src`。这两个子项目的生效代码只在各自的嵌套子项目里。
- `jstarcraft-core-storage/jstarcraft-core-storage-{cassandra,couchbase,dynamo,hbase}`。各只有一个 txt 笔记。

## 2. 分层与职责

各功能子项目内部的结构一致，以 codec、cache、storage 各子项目、communication、event、resource-api、script、transaction 为准：

- **契约**：子项目根包放接口和值对象，例如 `ContentCodec`、`StorageAccessor`、`EventChannel`、`TransactionManager`、`StreamManager`、`ScriptExpression`。
- **定义与元信息**：用 `XxxDefinition`、`XxxMetadata`、`XxxInformation` 描述一个可被框架处理的类型，例如 `CodecDefinition`、`StorageMetadata`、`CacheInformation`、`CommandDefinition`。
- **异常**：放在 `<模块>.exception` 包，见第 3 节。
- **实现**：按后端、格式或语言分子包，每个子包一个实现类，例如 `codec.json.JsonContentCodec`、`storage.hibernate.HibernateAccessor`、`event.kafka.KafkaEventChannel`、`script.groovy.GroovyExpression`、`transaction.redis.RedisTransactionManager`。实现子包不定义被别的子项目使用的契约。
- **策略**：可替换的算法抽成 `XxxStrategy` 接口，实现以集合的形式经构造器传入，使用时按名称选取。`CacheService` 接收 `Set<TransienceStrategy>` 和 `Set<PersistenceStrategy>` 即是这种做法。
- **装配**：业务对象用 Spring XML 装配，主代码不使用 `@Component`、`@Service`、`@Configuration`、`@Bean`（均为 0 处）。Spring 的注解只出现在基础设施类上：`schema` 包里的 Bean 后处理器和工厂用 `@Autowired`、`ApplicationContextAware`，切面类用 `@Aspect`（`LockableAspect`、berkeley 的 `TransactionAspect`），`HibernateAccessor`、`MyBatisAccessor` 在类上标 `@Transactional`。

## 3. 接口与数据契约

- **类型**：对外接口用 `java.lang.reflect.Type` 表达类型，不用 `Class`，例如 `ContentCodec.decode(Type, …)`。类型与字符串互转用 `TypeUtility.string2Type`、`TypeUtility.type2String`。
- **可存储、可缓存的对象**：实现 `IdentityObject<K extends Comparable>`，用 `getId()` 取主键。访问器的方法签名统一写成 `<K extends Comparable, T extends IdentityObject<K>>`。
- **访问器的方法名**：`StorageAccessor` 的四组方法名是其它访问器的参照：`getInstance`、`createInstance`、`deleteInstance`、`updateInstance`；按索引查询 `queryIdentities`、`queryInstances`；按条件查询 `queryIntersection`、`queryUnion`；计数 `countInstances`、`countIntersection`、`countUnion`；遍历 `iterate`、`iterateIntersection`、`iterateUnion`。
- **不可变定义对象**：用静态工厂 `instanceOf(...)` 创建，主代码有 16 个文件这样写，没有 `valueOf` 形式的工厂。
- **生命周期**：持有资源的组件提供显式的 `start()`、`stop()`，例如 `CacheService`、`EventChannel`。状态用 `LifecycleState` 表示，`CacheService` 用 `AtomicReference.compareAndSet` 保证只启动、停止一次。
- **异常**：每个子项目在 `<包>.exception` 下定义一个根类，命名 `XxxException`，继承 `RuntimeException`，提供无参、`String`、`Throwable`、`String` 加 `Throwable` 四个构造器，并声明 `serialVersionUID`；细分的异常继承这个根类。两处例外：`monitor` 没有统一的根类，`RouteException` 与 `LogException` 各自独立；`resource-api` 的根类也叫 `StorageException`，和 `storage-api` 的 `StorageException` 是两个不同的类。
- **错误信息**：中文，用方括号包住变量，例如 `"非法缓存类型[" + cacheClass.getName() + "]配置"`；需要多个占位时用 `StringUtility.format`，占位符是 `{}`。
- **对外接口的返回**：`ApiData<T>` 用 `checkStatus()` 表示成败、`getData()` 取数据；失败时抛 `ApiException`，带状态码 `status`。
- **事件**：见第 5 节。
- **任务执行**：`TransactionManager.execute(definition, task)` 固定了“加锁、`task.onForward()`、异常时 `task.onBackward(exception)`、`finally` 里解锁”的流程。

## 4. 持久化

- 统一入口是 `StorageAccessor`（`storage-api`）。每个后端提供 `XxxAccessor implements StorageAccessor` 和 `XxxMetadata implements StorageMetadata`，`StorageMetadata` 描述一个类型的名称、类、字段、主键、索引和版本字段。
- 主键类型是 `K extends Comparable`。主键的序列由 `IdentityFactory` 的实现提供（`common.identification` 包），访问器里按主键取对象的方法是 `getInstance(Class<T>, K)`。
- 查询只用契约里的方式表达：按索引名加 `StorageCondition`，或按 `Map<String, Object>` 条件取交集、并集，配 `StoragePagination` 分页。`StorageAccessor` 上没有各后端原生查询语言的入口。
- 事务：berkeley 用 `@BerkeleyTransaction` 加 `TransactionAspect` 以切面界定；hibernate、mybatis 的访问器在类上标 `@Transactional`，事务管理器由 Spring 配置提供。
- `cache` 建立在 `StorageAccessor` 之上：持久策略在 `CacheService.start()` 时拿到访问器，之后的回写都经过它。

## 5. 事件与异步

- 事件通道的契约是 `EventChannel`，两种模式由 `EventMode` 区分：`QUEUE`（点对点）和 `TOPIC`（订阅发布）。同一套契约覆盖两种模式，后端差异封装在 `XxxEventChannel` 里。
- 事件以它的类名作为地址。消费方实现 `EventMonitor`，用 `registerMonitor(Set<Class> types, EventMonitor monitor)` 按事件类型注册；生产方调 `triggerEvent(Object event)`。
- 通道是有状态的对象：使用前 `start()`，用完 `stop()`。

## 6. 外部系统对接

- 每个外部系统对应一个子包或嵌套子项目，差异封装在单独的类里，契约层不出现第三方类型。codec、event、io、script、transaction 的外部客户端依赖在这些子项目的 pom 里一律标 `<optional>true</optional>`，不会传递给使用方，使用方按要用的后端自行引入。
- 只有子项目核心功能必需的库才是普通依赖，例如 communication 的 Netty、cache 和 elasticsearch 的 Javassist。
- 任务执行类的对接以 `TransactionManager` 为参照：`task.onForward()` 返回后检查当前时刻是否已晚于 `TransactionDefinition.most`（最多锁定到的时刻），已晚于就抛 `TransactionExpiredException`；任务异常时调 `task.onBackward` 回滚；解锁放在 `finally` 里，保证加锁后一定解锁。

## 7. 可测试性

- 一套契约有多种实现时，用抽象基类把契约固化成用例，每种实现一个子类，再用 `XxxTestSuite`（`@RunWith(Suite.class)`）聚合。`ContentCodecTestCase`、`EventChannelTestCase`、`StreamManagerTestCase` 都是这种结构。新增一种实现时要补对应的子类并登记到套件。
- 需要装配的用例用 Spring 测试上下文：`@RunWith(SpringJUnit4ClassRunner.class)` 加 `@ContextConfiguration`，测试代码中共 29 个测试类这样写。
- 外部中间件用 test 作用域的内嵌实现替代，例如 embedded-redis、kafka-junit4、embedded-rabbitmq、qpid-broker-core、de.flapdoodle.embed.mongo、embedded-elasticsearch、cassandra-unit、curator-test，关系型数据库用 H2。
- 依赖通过构造器传入，便于替换，例如 `CacheService` 的构造器接收 `StorageAccessor` 和两组策略。测试不使用 Mockito。

## 8. 设计原则与取舍

下面是项目里已经一致执行的做法。日期：未记录（2026-12-14 扫描确认仍然生效）。

1. **一个契约，多种后端。** 契约放在根包或 `*-api` 子项目，每种实现单独成包或成子项目。依据：codec 的 12 个 `XxxContentCodec`、storage 的 8 个后端实现子项目、event 的 11 个后端包、transaction 的 9 个后端包、script 的 8 种语言、resource 的 6 种格式。新增后端时照此办理，不改契约。
2. **第三方客户端依赖可选化。** 让使用方只引入用到的客户端。依据：各子项目 pom 的 `<optional>true</optional>`。
3. **Spring XML 装配，不在业务类上用 Spring 注解。** 依据：主代码 638 个文件里 `@Component`、`@Service`、`@Configuration`、`@Bean` 均为 0 处。需要新装配入口时，沿用 `schema` 包的做法：`XxxXmlHandler`（继承 `NamespaceHandlerSupport`）、`XxxXmlParser`（实现 `BeanDefinitionParser`）、`XxxAccessorFactory`，命名空间 `http://www.jstarcraft.com/core/<包路径>`，通过 `META-INF/spring.handlers`、`META-INF/spring.schemas` 注册。现有 7 处：`cache`、`communication`、`storage/berkeley`、`storage/lucene`、`storage/mongo`、`storage/mybatis`、`resource`。
4. **复用第三方实现，不重写。** 依据：8 个工具类直接继承第三方工具类（`StringUtility extends StringUtils` 等）；选择器封装第三方库（`JsoupCssSelector`、`JaywayJsonPathSelector`、`JaxenXpathSelector`）。
5. **显式生命周期。** 有资源的组件由使用方 `start()`、`stop()`，业务类不实现 Spring 的初始化、销毁回调，主代码没有 `@PostConstruct`。需要交给 Spring 管理生命周期时，由 `schema` 包里的工厂代劳：`CacheServiceFactory` 实现 `FactoryBean`、`InitializingBean`、`DisposableBean`，在 `afterPropertiesSet()` 里创建并 `start()` 缓存服务，在 `destroy()` 里 `stop()`。

## 9. 注意事项

- **README 不能当作事实来源。**
  - 现象：根 `README.md` 的子项目依赖表写 `core-cache` 依赖 `core-storage`、`core-transaction` 依赖 `core-common`，特性清单列了 `io` 的 FTP、SVN，`monitor` 的度量、节流等。
  - 实际：pom 里 `cache` 依赖 `storage-api`，`transaction` 依赖 `storage-hibernate` 和 `storage-mongo`；`io.ftp`、`io.svn`、`monitor.measure`、`monitor.throttle` 只有笔记，没有代码。
  - 做法：结构与依赖以 pom 和 reactor 为准，功能是否实现以 `src/main/java` 下有没有 Java 文件为准。
  - 依据：各子项目 `pom.xml`、`mvn -o -B validate` 的 reactor 列表、源码目录清单。
- **`com.jstarcraft.core.resource.format` 是跨 jar 的拆分包。** 这个包里的 `FormatAdapter` 在 `resource-api`，各 `XxxFormatAdapter` 分别在 6 个格式子项目里。往这个包加类要确认它该落在哪个子项目；JPMS 或某些工具会拒绝拆分包。
  - 依据：7 个 resource 子项目的 `src/main/java` 目录。
- **`jdk.tools` 是 system 作用域依赖。** `common` 的 pom 声明了 `jdk.tools:jdk.tools:1.8`，`systemPath` 是 `${JAVA_HOME}/lib/tools.jar`，这个文件只有 JDK 8 有。
  - 做法：用 JDK 8 构建。2026-12-14 在 JDK 1.8.0_281 上 `mvn -o -B test-compile` 通过，其它 JDK 版本未验证。
  - 依据：根 `pom.xml` 的 `dependencyManagement` 与 `jstarcraft-core-common/pom.xml`。
