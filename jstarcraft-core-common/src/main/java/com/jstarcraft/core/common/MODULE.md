# com.jstarcraft.core.common 契约（MODULE.md）

> 动这个模块之前阅读。只写长期稳定的内容：核心接口、核心类的职责与关系，仍然生效的设计决策。未处置的问题放同目录的 ISSUES.md。

## 1. 定位与边界

common 是全仓库的基础构件层：提供跨模块契约（IdentityObject、LifecycleState、ApiData/ApiException）、类型与反射解析（reflection）、哈希函数（hash）、标识生成（identification）、配置项（configuration）、位图与布隆过滤器（bit/bloomfilter）、内存编译（compilation）、元组（tuple）、数据格式转换与选择器（conversion/selection）、历法表达式（instant）、组合锁切面（lockable）、加解密与验证码（security）。
不负责：业务逻辑；Spring XML 装配（本模块内无 spring.handlers/schema）；网络与调度（net、schedule 仅有笔记）。

## 2. 核心接口与核心类

**ApiData**
- 角色：API 调用结果的标准封装接口。
- 职责：getData() 携带结果数据，checkStatus() 判定调用是否成功。
- 相关：与 ApiException 构成 api 包的成败两侧行为。

**ApiException**
- 角色：接口调用异常根类，继承 RuntimeException。
- 职责：携带 int status 状态码，构造器受保护，细分异常由子类承担。
- 相关：与 ApiData.checkStatus() 对应。

**LifecycleState**
- 角色：组件生命周期状态枚举。
- 职责：只有 STARTED、STOPPED 两态，供显式 start()/stop() 流程做状态判定。
- 相关：cache 的 CacheService 与 persistence 包、communication 的 CommandDispatcher 与 NettyConnector 引用。

**IoUtility**
- 角色：IO 工具类。
- 职责：继承 commons-io 的 IOUtils，原样暴露其静态方法，无新增成员。
- 相关：codec 等子项目直接使用。

### 包一览表

| 包 | 一句话职责 | MODULE.md |
| --- | --- | --- |
| api | API 结果与异常契约 | —（上文卡片） |
| bit | 位图抽象与本地/Redis 实现 | [bit/MODULE.md](bit/MODULE.md) |
| bloomfilter | 布隆过滤器（BitMap 版与 Redisson 版） | [bloomfilter/MODULE.md](bloomfilter/MODULE.md) |
| compilation | javax.tools 内存编译与类加载 | [compilation/MODULE.md](compilation/MODULE.md) |
| configuration | Configurator 抽象与 string/type 两族实现 | [configuration/MODULE.md](configuration/MODULE.md) |
| conversion | JSON/CSV/XML/YAML 序列化与查询工具 | [conversion/MODULE.md](conversion/MODULE.md) |
| hash | HashFunction 接口与 HashUtility 静态哈希库 | [hash/MODULE.md](hash/MODULE.md) |
| identification | 63 位分段标识定义与各类标识工厂 | [identification/MODULE.md](identification/MODULE.md) |
| instant | 公历/农历/节气/干支与 CRON 表达式 | [instant/MODULE.md](instant/MODULE.md) |
| instantiation | 仅有笔记（instantiation.txt），暂无代码 | — |
| io | IOUtils 扩展 | —（上文卡片） |
| lifecycle | 生命周期状态枚举 | —（上文卡片） |
| lockable | 组合锁与 @Lockable 切面 | [lockable/MODULE.md](lockable/MODULE.md) |
| net | 仅有笔记（net.txt），暂无代码 | — |
| reflection | Type 字符串解析（ANTLR）与反射工具 | [reflection/MODULE.md](reflection/MODULE.md) |
| schedule | 仅有笔记（schedule.txt），暂无代码 | — |
| security | 加解密与验证码（security、security.captcha） | [security/MODULE.md](security/MODULE.md) |
| selection | CSS/JSONPath/XPath/正则选择器 | [selection/MODULE.md](selection/MODULE.md) |
| tuple | Unit~Dectet 固定元组与 MapTuple | [tuple/MODULE.md](tuple/MODULE.md) |
| utility（common 包之外） | 通用静态工具类与基础数据结构 | [../utility/MODULE.md](../utility/MODULE.md) |

## 3. 协作关系

common 处于依赖图最底层，被 codec、storage-api、io、monitor、script 直接依赖（compile 作用域），cache、communication、event、transaction 经传递依赖使用。跨模块使用的类：

- codec：JsonUtility（conversion.json）、TypeUtility、ReflectionUtility、Specification、IoUtility、ClassUtility、NumberUtility、StringUtility、PressUtility。
- storage-api：IdentityObject、TypeUtility、ReflectionUtility、Specification。
- io：CsvUtility、KeyValue、PackageUtility.PackageScanner、RandomUtility、StringUtility。
- monitor：StringHashFunction（HashCycle 负载均衡）。
- cache、communication（传递依赖）：LifecycleState；SensitivityQueue 与 DelayElement（DelayedHashMap 的过期条目、NettyTcpClientConnector 的过期会话）。

## 4. 设计决策

暂无已确认的设计决策。
