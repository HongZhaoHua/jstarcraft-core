# com.jstarcraft.core.common.hash 契约（MODULE.md）

> 动这个模块之前阅读。只写长期稳定的内容：核心接口、核心类的职责与关系，仍然生效的设计决策。未处置的问题放同目录的 ISSUES.md。

## 1. 定位与边界

通用哈希函数库：类型化接口加 HashUtility 静态实现集合，供 bloomfilter、monitor 等以注入 HashFunction 的方式使用。
不负责：加密学哈希（MD5/SHA 在 security 包 SecurityUtility）；不维护任何哈希表数据结构。

## 2. 核心接口与核心类

**HashFunction**
- 角色：哈希函数顶层接口。
- 职责：唯一方法 int hash(T data)。
- 相关：StringHashFunction、IntegerHashFunction 是它的泛型特化标记接口；HashFamily 按 Random 产出实例。

**HashFamily**
- 角色：哈希函数族接口。
- 职责：getHashFunction(Random) 从族中取一个函数实例，供需要随机挑选哈希函数的场景使用。
- 相关：本仓库主代码中只有接口定义，无实现。

**HashUtility**
- 角色：静态哈希函数库，全部为 public static 方法。
- 职责：整数哈希 murmur2/murmur3/rj/tw 的 NumberHash32；字符串哈希 additive、ap、bernstein、bkdr、bp、crc、dek、djb、elf、fnv0、fnv1、js、murmur1、murmur2、murmur3、oneByOne、pjw、rotating、rs、sdbm、tianl 等的 StringHash32/64，多数带 int seed 重载；universal、zobrist 需要调用方提供随机表。
- 相关：BitMapBloomFilter 经 HashFunction 注入间接使用其算法；monitor 的 HashCycle 接收 StringHashFunction 实例。

## 3. 协作关系

- monitor 的 HashCycle 构造时注入 StringHashFunction，按节点哈希值轮转选择（负载均衡）。
- bloomfilter 的 BitMapBloomFilter(bits, functions...) 对每个元素依次调用各 HashFunction.hash 并取模映射到 BitMap 的位，哈希函数由调用方从 HashUtility 的算法封装注入。
- HashUtilityTestCase 以固定输入断言固定哈希值（例如 murmur2NumberHash32(1656899) == -1434001724、murmur3StringHash32("abcdefghijklmnopqrstuvwxyz1234567890") == 1683129604），把哈希结果当作稳定契约。

## 4. 设计决策

- 算法以 HashUtility 静态方法集中提供，HashFunction 接口保持单方法薄封装便于组件注入；依据：HashUtility 全 static、HashFunction 单方法；理由：代码与笔记中未说明（hash.txt 仅列参考资料链接）。
- 哈希结果被视为长期稳定值，用固定断言锁定；依据：HashUtilityTestCase.testNumberHash32/testStringHash32；日期：未记录（2026-12-14 扫描确认仍生效）。
