# com.jstarcraft.core.utility 契约（MODULE.md）

> 动这个模块之前阅读。只写长期稳定的内容：核心接口、核心类的职责与关系，仍然生效的设计决策。未处置的问题放同目录的 ISSUES.md。

## 1. 定位与边界

utility 提供全仓库通用的静态工具类与基础数据结构：字符串、数值、数组、类、包扫描、URI、属性等 XxxUtility，以及键值对、延时元素、敏感度队列、原子浮点数、并发集合。工具类的惯例是继承第三方工具基类（commons-lang3、commons-io、commons-beanutils），在自有方法之外原样暴露第三方静态方法。
不负责：领域构件（在 com.jstarcraft.core.common 各包）；除 RandomUtility 的全局随机源外不持有全局状态。

## 2. 核心接口与核心类

**StringUtility**
- 角色：字符串处理统一入口，继承 org.apache.commons.lang3.StringUtils。
- 职责：定义 UTF-8 CHARSET 与常用符号常量（COLON、COMMA 等）；format(template, Object...) 用 SLF4J MessageFormatter 按 `{}` 占位格式化，format(template, Map) 按 `@{key}` 占位替换；reflect、escapeJava、unescapeJava。
- 相关：全仓库日志与异常消息的统一格式化入口。

**KeyValue**
- 角色：可变键值对。
- 职责：getKey/setKey、getValue/setValue（setter 返回旧值）；equals/hashCode 基于 EqualsBuilder/HashCodeBuilder；标注 @CsvConfiguration 与 @JsonIgnore 支持序列化。
- 相关：io 等子项目将其作为通用二元结构；16 个 Double2XxxKeyValue 等基本类型特化版避免装箱。

**NumberUtility**
- 角色：数值转换工具，继承 org.apache.commons.lang3.math.NumberUtils。
- 职责：convert(Number|String, Class) 把数值转为指定类型，覆盖基本类型、BigInteger/BigDecimal 与 AtomicInteger/AtomicLong，不支持的类型抛 IllegalArgumentException。
- 相关：codec 与 storage 的数值转换器使用。

**ClassUtility**
- 角色：类工具，继承 org.apache.commons.lang3.ClassUtils。
- 职责：classes2Bytes 把 Class 导出为字节码 Map，bytes2Classes 用 MemoryClassLoader 从字节码 Map 还原 Class。
- 相关：与 compilation 包的 MemoryCompiler/MemoryClassLoader 配套；codec、storage 的元数据解析使用。

**PackageUtility**
- 角色：包扫描工具。
- 职责：PackageScanner 按包名扫描 file 与 jar 协议下的 .class，跳过含 `$` 的匿名类；用 ClassLoader.loadClass 而非 Class.forName，避免触发 static 初始化。
- 相关：io 等需要按包发现类的子项目使用。

**RandomUtility**
- 角色：随机数统一入口。
- 职责：持有全局共享 Random（默认种子 0），setRandom/setSeed 可替换或重置以获得可复现序列；提供 randomBoolean/Bytes/Integer/Long/Float/Double/String 系列，数值区间前闭后开。
- 相关：需要随机或可复现随机的组件统一经它取随机源。

**SensitivityQueue**
- 角色：基于 PriorityQueue 与 ReentrantLock 的 Delayed 阻塞队列，实现 BlockingQueue。
- 职责：构造参数 sensitivity（毫秒）封顶单次 await 时长；add() 在新元素更早到期时 signalAll 立即唤醒；take()/poll(timeout) 只吐出已到期元素。
- 相关：与 DelayElement 配对使用。

**DelayElement**
- 角色：通用延时元素，实现 java.util.concurrent.Delayed。
- 职责：包装 content 与到期时间 expire（Date/Instant），getDelay 按毫秒计算剩余延迟；compareTo 在延迟相同时用 hashCode 决出次序，维持 PriorityQueue 的比较约束。
- 相关：DelayInteger/DelayLong/DelayFloat/DelayDouble 为基本类型特化版。

### 其余类

| 类 | 一句话职责 |
| --- | --- |
| ArrayUtility / PropertyUtility | 继承 ArrayUtils / PropertyUtils，无新增成员 |
| AtomicDouble / AtomicFloat | 原子浮点数：值以位模式存入 volatile long，经 AtomicLongFieldUpdater 做 CAS |
| AtomicDoubleArray / AtomicFloatArray | 原子浮点数组：get/set/lazySet/getAndSet/compareAndSet/getAndAdd/addAndGet |
| ConcurrentHashSet | 以 ConcurrentHashMap（占位 Object 值）实现的并发 Set |
| DelayInteger / DelayLong / DelayFloat / DelayDouble | 基本类型内容的 Delayed 元素 |
| Double2DoubleKeyValue 等 16 个 | 基本类型键值对，getKey/setKey/getValue/setValue（setter 返回旧值） |
| NameThreadFactory | 以"线程组名:序号"命名的 ThreadFactory |
| Neighborhood | 用 TreeSet 加 synchronized 维护的 k 近邻集合，updateNeighbor 与边界值比较后决定替换 |
| PressUtility | zip/unzip、7Z 与 Commons Compress 多格式压缩解压（已标注 @Deprecated） |
| UriUtility | 从文本提取 URL、封装 data URI |

## 3. 协作关系

一次典型使用（cache 的 DelayedHashMap）：条目写入时包装为 DelayElement 放入静态 SensitivityQueue；后台线程 take() 阻塞等待最早到期元素（等待不超过 sensitivity 毫秒）；到期后取出并从映射移除。communication 的 NettyTcpClientConnector 以同一对类管理过期会话。
StringUtility.format、NumberUtility.convert、ClassUtility 是 codec 与 storage 的常用底座；ClassUtility 与 compilation 包构成"编译→字节码→加载"闭环。

## 4. 设计决策

- SensitivityQueue 以固定敏感度毫秒数截断等待，换取新增更早到期元素时及时唤醒；依据：SensitivityQueue.take()/poll() 中以 sensitivity 封顶 await 时长、add() 的 signalAll；日期：未记录（2026-12-14 扫描确认仍生效）。
- RandomUtility 的全局 Random 默认种子为 0，使默认随机序列可复现；依据：RandomUtility 字段初始化；理由：代码与笔记中未说明。
- 工具类继承第三方工具基类以直接复用其静态方法；依据：StringUtility、ArrayUtility、ClassUtility、NumberUtility、PropertyUtility 的 extends 声明；理由：代码与笔记中未说明。
