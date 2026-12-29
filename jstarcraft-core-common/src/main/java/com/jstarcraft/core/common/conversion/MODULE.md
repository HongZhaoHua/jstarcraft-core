# com.jstarcraft.core.common.conversion 契约（MODULE.md）

> 动这个模块之前阅读。只写长期稳定的内容：核心接口、核心类的职责与关系，仍然生效的设计决策。未处置的问题放同目录的 ISSUES.md。
> 所在子项目的整体定位与依赖见 [PROJECT.md](../../../../../../../../PROJECT.md)。

## 1. 定位与边界

本模块负责数据格式转换：`ConversionUtility` 做任意对象到目标类型的通用转换；`json`/`xml`/`yaml` 子包分别基于 Jackson 的 JsonMapper/XmlMapper/YAMLMapper 做对象与 JSON/XML/YAML 字符串互转；`csv` 子包基于 Apache Commons CSV 做对象与 CSV 行互转；`csv.query` 子包生成 AWK 命令字符串，用于在 CSV 文件上执行查询与计数。本模块不负责配置项读取（configuration 包负责），也不实际执行 AWK 命令，只生成命令字符串。

## 2. 核心接口与核心类

**ConversionUtility**
- 角色：通用类型转换入口。
- 职责：`convert(Object, Type)` 按固定次序尝试转换——枚举（按序号或名称）、数值（经 NumberUtility）、`bindConverter` 注册到 Spring `GenericConversionService` 的自定义转换器，最后兜底 `JsonUtility.convert`；另提供八种基本类型的 `primitiveToWrap` 装箱方法。
- 相关：兜底链依赖 json 包；被 csv 包的 `CsvUtility` 调用做字段级转换。

**JsonUtility**
- 角色：JSON 工具，本模块事实上的转换底座。
- 职责：静态 `JsonMapper` 配置为字段可见、忽略未知属性、注册 `JavaTimeModule`；提供对象与字符串互转、字符串与 `JsonNode` 互转、`Type` 与 `JavaType` 互转、escape/unescape、格式化与 `convert`；`registerModule` 供外部注册自定义序列化器。
- 相关：与 XmlUtility/YamlUtility 共用同一套 Jackson 配置模式。

**CsvUtility**
- 角色：CSV 与对象互转工具。
- 职责：按 `@CsvConfiguration` 声明的字段顺序把对象写成 CSV 行或从 CSV 行还原对象（反射元数据缓存在 `CsvInformation`）；递归处理枚举、原始类型、字符串、`Date`/`Instant`、数组、`Collection`、`Map`；字符串值统一以分号结尾；提供 `escapeCsv`/`unescapeCsv`。
- 相关：字段值转换调用 `ConversionUtility`；分号结尾规则为 csv.query 包的 AWK 搜索服务。

**XmlUtility**
- 角色：XML/HTML 工具，继承 Spring `DomUtils`。
- 职责：`getUniqueElement` 取唯一子元素；`marshal`/`unmarshal` 用 JAXB 经内部 `Wrapper` 类序列化/反序列化对象列表；XML 1.0/1.1 与 HTML 3/4 的转义与反转义；`prettyXml`（XmlMapper）与 `prettyHtml`（Jsoup）格式化。
- 相关：内部类 `Wrapper` 解决 JAXB 泛型列表的编解码。

**YamlUtility**
- 角色：YAML 工具。
- 职责：静态 `YAMLMapper`（配置与 JsonUtility 一致），提供 `object2String`/`string2Object` 与 `registerModule`。
- 相关：与 JsonUtility 同构，功能面较窄。

**AwkCommand**
- 角色：AWK 命令构造器。
- 职责：以分隔符、引号与属性名列表构造；`equal`/`greaterThan`/`in` 等方法生成 `SimpleCondition`，`and`/`or` 组合成 `ComplexCondition`；`count`/`query` 把条件拼成完整的 gawk 命令字符串（BEGIN 段用 FPAT 正则识别含引号/逗号/中文的字段，并把条件登记的数组变量写入 BEGIN 段）。
- 相关：类 Javadoc 注明 FPAT 依赖 gawk 4 以上版本。

其余类一览：

| 类名 | 职责 |
| --- | --- |
| CsvConfiguration | 类型注解，声明参与 CSV 序列化的字段顺序；已标注 `@Deprecated`。 |
| CsvInformation | 包级私有类，缓存目标类的无参构造器与反射 `Field` 数组。 |
| AwkCondition | AWK 条件接口，输出 BEGIN 段与 END 段的附加内容。 |
| AwkOperator | AWK 运算符枚举：&&、==、>=、>、in、<=、<、!=、||。 |
| SimpleCondition | 单字段条件，`toString` 生成 `$index operator value` 片段，IN 条件在 BEGIN 段展开数组。 |
| ComplexCondition | 两个条件的 AND/OR 组合，递归拼接内容。 |
| TypeJacksonSerializer / TypeJacksonDeserializer | 把 `java.lang.reflect.Type` 以字符串形式写入/读出 JSON（经 `TypeUtility.type2String`/`string2Type`），解决反射类型无法直接序列化的问题。 |
| BigDecimalJacksonSerializer / BigDecimalJacksonDeserializer | 把 `BigDecimal` 以字符串形式写入/读出，避免数值精度丢失与科学计数法表示。 |

## 3. 协作关系

1. 通用转换链：调用方传入对象与目标 `Type`，`ConversionUtility.convert` 依次尝试枚举、数值、已注册转换器；都不适用时 `JsonUtility.convert` 先按 JSON 文本读入，失败再走 `convertValue` 语义转换。
2. CSV 写读：`@CsvConfiguration({"id","name"})` 标注类，`CsvUtility.object2String` 逐字段写出（字符串以分号结尾），`string2Object` 按同一顺序还原，字段值经 `ConversionUtility` 转换。
3. CSV 查询：`AwkCommand.equal(...)` 等方法登记条件并返回条件对象，`and`/`or` 组合后交 `count`/`query` 生成 gawk 命令，由使用方在命令行执行完成文件级过滤。
4. Jackson 自定义类型：使用方经 `JsonUtility.registerModule`（或 YamlUtility 同名方法）把四个 Jackson 序列化器注册进模块。

## 4. 设计决策

1. JSON/XML/YAML 统一走 Jackson 三个 Mapper，配置保持一致（字段可见、JavaTimeModule、可注册模块）。（依据：JsonUtility.java、XmlUtility.java、YamlUtility.java 的静态初始化块。日期：未记录（2026-12-14 扫描确认仍生效）。）
2. CSV 字符串值统一以分号结尾，类 Javadoc 注明目的为"兼容null与AWK搜索"。（依据：CsvUtility.java 类 Javadoc。日期：未记录（2026-12-14 扫描确认仍生效）。）
3. CSV 文件级查询选择生成 gawk 命令而非自行解析，FPAT 正则处理引号内逗号，要求 gawk 4 以上。（依据：AwkCommand.java 类 Javadoc 与 awk.txt 参考链接。日期：未记录（2026-12-14 扫描确认仍生效）。）
4. 通用转换以 JSON 语义兜底。（依据：ConversionUtility.convert 的实现；理由：代码与笔记中未说明。日期：未记录（2026-12-14 扫描确认仍生效）。）
