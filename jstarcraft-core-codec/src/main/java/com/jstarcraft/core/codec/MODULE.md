# com.jstarcraft.core.codec 契约（MODULE.md）

> 动这个模块之前阅读。只写长期稳定的内容：核心接口、核心类的职责与关系，仍然生效的设计决策。未处置的问题放同目录的 ISSUES.md。

## 1. 定位与边界

本模块是 JStarCraft Core 的消息编解码契约层：`ContentCodec` 是全部格式的统一入口，`specification` 子包是各格式共用的类型登记与属性选择模型。它负责"Java 对象如何与字节流互转"的类型收集、属性挑选与格式分派，不负责网络传输、持久化映射和具体中间件；`bson`、`hocon`、`properties`、`protobuf`、`rdf`、`smile`、`toml` 七个格式包仅有设计笔记，暂无代码。

## 2. 核心接口与核心类

**ContentCodec**
- 角色：全部格式的统一编解码接口，模块顶层包的契约。
- 职责：约定 `encode(Type, Object, OutputStream)`、`encode(Type, Object)`、`decode(Type, InputStream)`、`decode(Type, byte[])` 四个方法，全部按 `java.lang.reflect.Type` 表达类型。
- 相关：12 个格式包各有一个实现；`storage-api`、`communication`、`event` 是使用方。

**CodecDefinition**
- 角色：协议定义，编解码前的类型登记簿；私有构造器，静态工厂 `instanceOf(Type...)`/`instanceOf(Collection)`。
- 职责：`findDependentClasses` 从给定 `Type` 递归收集非 static、非 transient 字段的依赖类，按类型名排序后为每个类分配从 1 开始的代号并构建 `ClassDefinition`；`getClassDefinition(int)`/`getClassDefinition(Class)` 按代号或类型查询，未登记的类抛 `CodecDefinitionException`；`toBytes`/`fromBytes` 把定义本身序列化为字节。
- 相关：持有全部 `ClassDefinition`；被各 `XxxContentCodec` 与 standard/thrift 的转换器上下文查询。

**ClassDefinition**
- 角色：一个具体类型在协议中的定义：代号、类名、`Specification` 规范、无参构造器与属性表。
- 职责：`instanceOf` 按 `ProtocolConfiguration.Mode`（默认 FIELD，另有 METHOD、SPECIFY）收集属性并响应 `@ExcludeProperty`；构造时查找并缓存无参构造器，`getInstance()` 用它反射建实例；`writeTo`/`readFrom` 按"short 代号 + 规范记号 + 类名 + 属性表"读写定义；静态 `getMark(Specification)` 给出各规范的头字节（高 4 位）。
- 相关：聚合 `PropertyDefinition`；规范记号由 `StandardConverter` 的 `TYPE_MASK`/`MARK_MASK` 解析。

**PropertyDefinition**
- 角色：一个属性的定义：名称、代号、泛型 `Type`、`Specification` 规范与取值/赋值通道。
- 职责：`getValue`/`setValue` 优先走 getter/setter，无则直接读写 `Field`，通道在构造时 `setAccessible(true)`。
- 相关：由 `ClassDefinition` 按属性名排序后聚合为数组。

**ClassMatcher**
- 角色：`Class` 到值 `T` 的匹配器，键为内部类 `Clazz`（缓存类名与哈希，按引用相等比较）。
- 职责：`set(Class, T)` 向类、接口两张映射登记；`match(Class)` 依次按精确类、`Enum.class` 兜底、父类链、数组兼容性、接口继承链查找。本模块主流程未使用它，仅 `ClassMatcherTestCase` 覆盖。
- 相关：独立于 `CodecDefinition`。

**ProtocolConfiguration**
- 角色：类级注解，声明属性收集模式。
- 职责：内嵌枚举 `Mode` 定义 FIELD（字段）、METHOD（getter/setter）、SPECIFY（指定）三种模式，由 `ClassDefinition.instanceOf` 解释。
- 相关：与 `ExcludeProperty`、`IncludeProperty` 配合。

**ExcludeProperty**
- 角色：字段与方法级注解。
- 职责：FIELD/METHOD 模式下把标注成员排除出协议属性表。
- 相关：由 `ClassDefinition.instanceOf` 逐成员检查。

**IncludeProperty**
- 角色：字段与方法级注解。
- 职责：按 Javadoc 语义配合 `Mode.SPECIFY` 标注要包含的属性。
- 相关：由 `ClassDefinition.instanceOf` 逐成员检查。

**CodecException**
- 角色：模块异常根类，继承 `RuntimeException`，4 个构造器与 `serialVersionUID`。
- 职责：编解码失败的统一出口；各 `XxxContentCodec` 捕获底层异常后统一包装为它抛出。
- 相关：`exception` 包的两个子类继承它。

**CodecConvertionException**
- 角色：协议转换异常。
- 职责：standard、thrift 的转换器在实例化、取值、赋值或遇到未知标记时抛出。
- 相关：继承 `CodecException`。

**CodecDefinitionException**
- 角色：协议定义异常。
- 职责：查询未登记类型、定义读写失败时抛出。
- 相关：继承 `CodecException`。

| 类 | 基于的第三方库 | 配套 Converter 体系 |
| --- | --- | --- |
| JsonContentCodec | Jackson `JsonMapper`（jackson-databind、jsr310 由 common 传递提供） | 无，`CodecDefinition` 仅保存不参与转换 |
| CborContentCodec | Jackson `CBORFactory` | 无，构造器不接收 `CodecDefinition` |
| IonContentCodec | Jackson `IonObjectMapper` | 无，构造器不接收 `CodecDefinition` |
| YamlContentCodec | Jackson `YAMLMapper` | 无 |
| MessagePackContentCodec | Jackson `MessagePackFactory` | 无，额外注册 BigDecimal 序列化器 |
| CsvContentCodec | commons-csv（由 common 传递提供） | 有：`CsvContext`/`CsvConverter` 与 `CsvReader`/`CsvWriter` |
| StandardContentCodec | 无，自研二进制协议 | 有：`StandardContext`/`StandardConverter` 与 `StandardReader`/`StandardWriter`/`StandardReference` |
| HessianContentCodec | Hessian 4.0.63 | 有：`hessian.converter` 12 组 java.time Serializer/Deserializer 挂到 `ExtSerializerFactory` |
| KryoContentCodec | Kryo 4.0.2 | 无，构造时把 `CodecDefinition` 中的类型连同多维数组注册进 `Kryo` |
| AvroContentCodec | Apache Avro 1.10.0 | 有但已废弃：`AvroContext`/`AvroConverter`/`AvroReader`/`AvroWriter` 标注 `@Deprecated`；现行路径是 `AvroData` 与 `AvroDatumReader`/`AvroDatumWriter` 加 `conversion` 包的逻辑类型转换 |
| ThriftContentCodec | libthrift 0.14.0 | 有：`ThriftContext`/`ThriftConverter`，`TProtocol` 由构造器注入的 `Function<TTransport, TProtocol>` 创建 |
| XmlContentCodec | XStream 1.4.19 | 无，`AnyTypePermission` 放开全部类型 |

## 3. 协作关系

1. 使用方把业务涉及的全部 `Type` 交给 `CodecDefinition.instanceOf(types)` 得到协议定义，再用它构造所选格式的 `XxxContentCodec`，如 `new JsonContentCodec(definition)`、`new StandardContentCodec(definition)`、`new KryoContentCodec(true, 5, definition)`；Avro 与 Thrift 的构造器分别另收编解码器工厂与 `Function<TTransport, TProtocol>`。
2. 编码：入口先调 `Specification.getSpecification(type)`（`Specification` 在 common 子项目的 `com.jstarcraft.core.common.reflection` 包）定规范，standard/csv/thrift 据此从上下文的静态 `EnumMap` 取 `XxxConverter`，并经 `codecDefinition.getClassDefinition(...)` 取类型定义；对象转换器用 `ClassDefinition.getInstance()` 建实例，逐个 `PropertyDefinition.getValue` 并按属性规范递归分派，最后按同样顺序反向完成解码：读类型头、查定义、建实例、逐属性赋值。standard 用 `StandardReference` 把重复出现的对象记为引用索引。
3. Jackson 系格式（json/cbor/ion/yaml/msgpack）不走 Converter：`JsonUtility.type2Java(type)` 把 `Type` 转成 Jackson JavaType 后直接读写，`Type` 本身的值由 common 的 `TypeJacksonSerializer`/`TypeJacksonDeserializer` 处理。
## 4. 设计决策

- 类型必须先登记进协议定义才能编解码：`CodecDefinition.getClassDefinition(Class)` 对未登记类抛 `CodecDefinitionException`（`specification/CodecDefinition.java`）；无参构造器约束（`codec.txt` 条目一）由 `ClassDefinition` 构造器缓存无参构造器、解码时 `getInstance()` 反射建实例落实；协议定义本身可用 `toBytes`/`fromBytes` 序列化，供跨进程对齐代号表（`CodecDefinitionTestCase.testByte` 验证往返一致）。
- 按 `java.lang.reflect.Type` 而不是 `Class` 编解码，且对象、枚举、数组、集合、映射必须是具体类型、不能有通配符（`codec.txt` 条目二）：`ContentCodec` 方法签名全部是 `Type`（`ContentCodec.java`），`CodecDefinition.findDependentClasses` 遇 `TypeVariable`/`WildcardType` 抛 `CodecException`。
- 自研 standard 格式参考 ProtocolBuffer 与 AMF3（`StandardConverter` 类注释、`standard/standard.txt`）：字节头高 4 位存规范记号、低 4 位存子标记，数值采用变长编码并把正负与极值编进标记位（`standard/converter/NumberConverter.java`）。
- 日期：未记录（2026-12-14 扫描确认仍生效）。
