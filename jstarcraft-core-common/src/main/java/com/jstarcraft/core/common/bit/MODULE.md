# com.jstarcraft.core.common.bit 契约（MODULE.md）

> 动这个模块之前阅读。只写长期稳定的内容：核心接口、核心类的职责与关系，仍然生效的设计决策。未处置的问题放同目录的 ISSUES.md。

## 1. 定位与边界

位图抽象与实现：BitMap 接口统一"按位 get/set/unset 加 capacity/count/bits"，实现分本地（BitSet、byte[]、int[]、long[]）与全局 Redis（Redisson）两类。
不负责：哈希函数与布隆过滤逻辑（bloomfilter 包）。

## 2. 核心接口与核心类

**BitMap**
- 角色：位图顶层接口，泛型参数 T 为 bits() 的返回类型。
- 职责：get/set/unset 的单位与 int[] 批量重载；capacity 返回容量、count 返回已置位数、bits 导出底层位数据。
- 相关：bloomfilter 的 BitMapBloomFilter 以它为位存储。

| 类 | 一句话职责 |
| --- | --- |
| LocalBitSetMap | java.util.BitSet 实现，逻辑位换算为字节内高位在前的物理位 |
| LocalByteArrayMap / LocalIntegerArrayMap / LocalLongArrayMap | 原生数组实现，位序与 LocalBitSetMap 一致 |
| GlobalBitSetMap | Redisson RBitSet 实现，bits() 经 RBitSet 导出字节 |
| GlobalByteArrayMap | Redis 加 Lua 脚本批量 getbit/setbit，一次往返处理多位 |

## 3. 协作关系

BitMapBloomFilter 把元素哈希取模为位下标写入 BitMap，本地与全局实现可互换。BitMapTestCase 在内嵌 Redis 上以 assertArrayEquals 断言四种实现的 bits() 字节输出一致。

## 4. 设计决策

- 全局位操作以 Lua 脚本合并为一次网络往返；依据：GlobalByteArrayMap 静态初始化中的三段 Lua 脚本；日期：未记录（2026-12-14 扫描确认仍生效）。
- 本地实现的位序（字节内高位在前）与全局字节实现保持一致，由测试锁定；依据：BitMapTestCase.testBits；理由：代码与笔记中未说明。
