# com.jstarcraft.core.common.identification 契约（MODULE.md）

> 动这个模块之前阅读。只写长期稳定的内容：核心接口、核心类的职责与关系，仍然生效的设计决策。未处置的问题放同目录的 ISSUES.md。

## 1. 定位与边界

分布式与单机标识（ID）生成：63 位分段标识的定义与解析，加四类取号工厂（本机内存、时间戳雪花、Redis、ZooKeeper）。
不负责：标识的业务含义分配；Redisson 与 Curator 为 optional 依赖，使用对应工厂时由使用方自行引入。

## 2. 核心接口与核心类

**IdentityFactory**
- 角色：标识工厂接口。
- 职责：getDefinition() 暴露分段定义，getPartition() 暴露分区，getSequence() 产出下一个 64 位标识。
- 相关：四个工厂实现它。

**IdentityDefinition**
- 角色：63 位分段定义。
- 职责：构造时校验各段位数之和恰等于 DATA_BIT（63，最高位是符号位）；make(values) 按段位移与掩码拼出标识，parse(identity) 反解为各段值。
- 相关：IdentitySection 描述单段的位数与掩码。

**IdentityObject**
- 角色：可标识对象接口，泛型 K extends Comparable。
- 职责：getId() 取标识；compareTo 先按类全名、再按 id 排序。
- 相关：storage-api 以它作为实体主键契约。

**InstantIdentityFactory**
- 角色：雪花（SnowFlake）型工厂。
- 职责：三段标识（分区、毫秒时间戳差值、序列）；同毫秒内序列溢出则等待下一毫秒，时钟回拨抛 RuntimeException。
- 相关：IdentityDefinition 必须恰好 3 段。

**MiddlewareIdentityFactory**
- 角色：中间件取号工厂的抽象基类。
- 职责：两段标识（分区加序列）；本地序列到达 limit 时调用 getLimit(step) 向中间件前进一个步伐 step 并回拨序列，批量取号减少往返。
- 相关：三个子类分别对接 Redis 与 ZooKeeper。

| 类 | 一句话职责 |
| --- | --- |
| CacheIdentityFactory | 单机 AtomicLong 增量取号，两段定义 |
| RedisAtomicIdentityFactory | Redisson RAtomicLong.addAndGet(step) 取上界 |
| RedisMapIdentityFactory | Redisson RMap.addAndGet(partition, step)，多分区共用一个 key |
| ZooKeeperAtomicIdentityFactory | Curator DistributedAtomicLong.add(step) 取上界 |

## 3. 协作关系

一次典型使用：先 new IdentityDefinition(分段位数...) 定义段位；再按部署形态选工厂——单机用 CacheIdentityFactory 或 InstantIdentityFactory，跨进程用 MiddlewareIdentityFactory 子类（Redis 或 ZooKeeper，按 step 批量取号）；业务对象实现 IdentityObject 并以 getSequence() 的返回值作主键，parse(identity) 可反解各段。IdentityFactoryTestSuite 聚合五种工厂用例，Redis 与 ZooKeeper 用例分别用 embedded-redis 与 curator-test 的 TestingServer 内嵌启动。

## 4. 设计决策

- 标识为 63 位分段结构，各段位数之和必须恰为 63，构造时校验；依据：IdentityDefinition 构造器与 DATA_BIT 常量。
- identity.txt 的"主键策略"提出 [保留段][运营商段(至少 1 字节)][服务器位(至少 2 字节)][应用位(增量策略)] 的分段思路，水平切割按服务器 id 分片；IdentityDefinition/IdentitySection 提供任意分段，具体段位由使用方决定。依据：identity.txt。
- 中间件工厂按 step 批量取号；依据：MiddlewareIdentityFactory.getSequence() 的 limit/step 逻辑；日期：未记录（2026-12-14 扫描确认仍生效）。
