# com.jstarcraft.core.common.bloomfilter 契约（MODULE.md）

> 动这个模块之前阅读。只写长期稳定的内容：核心接口、核心类的职责与关系，仍然生效的设计决策。未处置的问题放同目录的 ISSUES.md。

## 1. 定位与边界

布隆过滤器抽象与两个实现：组合式 BitMapBloomFilter（任意 BitMap 加任意 HashFunction 数组）与 RedissonBloomFilter（直接包装 RBloomFilter）。
不负责：哈希算法本身（hash 包）与位存储（bit 包），只负责组合与参数公式。

## 2. 核心接口与核心类

**BloomFilter**
- 角色：布隆过滤器顶层接口。
- 职责：putElements/getElements 批量写入与探测（返回命中数）；bitSize/hashSize 暴露位容量与哈希个数；静态 optimalBits/optimalHashs/optimalElements/optimalProbability 按期望元素数与误判率计算最优参数。
- 相关：两个实现的统一契约。

**BitMapBloomFilter**
- 角色：组合式实现，泛型 `<E, M extends BitMap<?>>`。
- 职责：对每个元素逐个调用 HashFunction.hash 后 abs 取模映射为位下标，putElements 批量置位、getElements 统计全命中元素数。
- 相关：bit 包提供位存储，hash 包提供哈希函数。

**RedissonBloomFilter**
- 角色：Redis 版实现。
- 职责：包装 Redisson RBloomFilter；tryInit(元素数, 误判率) 冲突时抛异常；getElements/putElements 逐元素 contains/add。
- 相关：需要 Redis 环境（测试用 embedded-redis）。

## 3. 协作关系

典型构建：用 optimalBits(n, p) 与 optimalHashs(m, n) 计算参数，选择 LocalByteArrayMap 或 GlobalBitSetMap 作位存储，选定 HashFunction 数组后构造 BitMapBloomFilter。BloomFilterTestSuite 聚合本地与 Redisson 两个用例，二者继承同一抽象用例 BloomFilterTestCase。

## 4. 设计决策

- 过滤器只定义组合方式与参数公式，不绑定具体位存储与哈希函数；依据：BitMapBloomFilter 构造器签名；bloom-filter.txt 以 Guava BloomFilter 与 Orestes-Bloomfilter 为参考资料；日期：未记录（2026-12-14 扫描确认仍生效）。
