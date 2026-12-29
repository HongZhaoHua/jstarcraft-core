# com.jstarcraft.core.common.tuple 契约（MODULE.md）

> 动这个模块之前阅读。只写长期稳定的内容：核心接口、核心类的职责与关系，仍然生效的设计决策。未处置的问题放同目录的 ISSUES.md。

## 1. 定位与边界

固定长度元组：Tuple 持有 Object[] 按索引取值；Unit~Dectet 十个定长子类提供按位置的类型化访问；MapTuple 以名字到索引的映射提供按键访问。元素可变（setData/setX），equals/hashCode 基于 Arrays 比较全部元素。
不负责：不可变值对象语义；键到索引的映射表由使用方构建。

## 2. 核心接口与核心类

**Tuple**
- 角色：元组基类，实现 Iterable<Object>。
- 职责：getData(index[, Class])、setData(index, data)，以及 BigDecimal/BigInteger/Boolean/Byte 等按索引的类型化读取。
- 相关：Unit~Dectet 与 MapTuple 的基类。

**MapTuple**
- 角色：按键访问的元组，继承 Tuple。
- 职责：以 fastutil Object2IntMap<String> 维护名字到索引，getData(key)/setData(key, data) 据此定位元素。
- 相关：索引表由使用方保证与 datas 对齐。

| 类 | 一句话职责 |
| --- | --- |
| Unit / Duet / Triplet / Quartet / Quintet / Sextet / Septet / Octet / Nonet / Dectet | 一元到十元，getA()/getB() 等按位置的类型化读写 |

## 3. 协作关系

Unit~Dectet 复用 Tuple 的索引访问，各自把构造器收窄为固定元素数量；MapTuple 在 Tuple 之上加一层键到索引的映射。MapTuple 使用 fastutil 的 Object2IntMap（根 pom 统一 8.2.2 版）。

## 4. 设计决策

- 元数以 10 个固定长度子类表达，不做可变长元组；tuple.txt 记录 SOLO~DECTET 命名序列，代码采用 Unit~Dectet 命名；理由：代码与笔记中未说明。
