# com.jstarcraft.core.storage 契约（MODULE.md）

> 动这个模块之前阅读。只写长期稳定的内容：核心接口、核心类的职责与关系，仍然生效的设计决策。未处置的问题放同目录的 ISSUES.md。

## 1. 定位与边界

本模块定义 storage 板块的统一存储访问契约（子项目级信息见 [PROJECT.md](../../../../../../../PROJECT.md)）：`StorageAccessor` 是使用方操作所有存储的唯一入口，`StorageMetadata` 描述可存储类型的元信息，`StorageCondition` / `ConditionType` / `StoragePagination` / `StorageIterator` 是查询的原材料。本模块只定义契约：不连接存储、不管理连接与事务、没有实现类、没有测试。被存储的对象必须实现 `com.jstarcraft.core.common.identification.IdentityObject<K>`——`StorageAccessor` 全部方法的泛型签名 `T extends IdentityObject<K>` 强制了这一点。

## 2. 核心接口与核心类

**StorageAccessor**
- 角色：ORM 访问器接口，整个存储板块的核心契约。
- 职责：四组能力——基础增删查改（`getInstance` / `createInstance` / `deleteInstance` / `updateInstance` / `maximumIdentity` / `minimumIdentity`）；按索引查询（`queryIdentities` / `queryInstances`，入参为索引名 + `StorageCondition`）；交集与并集条件查询及计数（`queryIntersection` / `queryUnion` / `countIntersection` / `countUnion`，入参为 `Map<String,Object>` 字段名-值对）；迭代遍历（`iterate` / `iterateIntersection` / `iterateUnion`）。所有方法第一个参数是 `Class<T>`，返回主键映射或对象列表。
- 相关：由 storage 的 8 个实现子项目实现（gremlin 子项目尚无实现）；查询原材料来自 `StorageCondition`、`StoragePagination`、`StorageIterator`。

**StorageMetadata**
- 角色：一个可存储类型的元信息抽象。
- 职责：暴露 ORM 名称（`getOrmName`）、类（`getOrmClass`）、字段名称与类型（`getFields`）、主键字段名与类型（`getPrimaryName` / `getPrimaryClass`）、索引字段名集合（`getIndexNames`）、版本字段名（`getVersionName`）。
- 相关：由各实现子项目提供实现（见第 3 节对应表），通过 `StorageAccessor.getAllMetadata()` 暴露。

**StorageCondition**
- 角色：一次条件查询的值对象。
- 职责：持有一个 `ConditionType` 与一组条件值；构造时以 `ConditionType.check` 校验值数量，不合法抛 `StorageQueryException`。
- 相关：与 `ConditionType` 成对使用，传入 `queryIdentities` / `queryInstances`。

**ConditionType**
- 角色：条件类型枚举。
- 职责：定义 All、Between、Equal、Higher、In、Like、Lower、Unequal 8 种条件，每种以 `minimum`/`maximum` 约束条件值数量（Between 要求 2 个，In 允许任意多个）。
- 相关：被 `StorageCondition` 持有；各实现按类型翻译为索引游标、HQL、Criteria 或 QueryWrapper。

**StoragePagination**
- 角色：分页参数值对象。
- 职责：不可变；`page` 与 `size` 至少为 1（构造器检查）；`getFirst` / `getLast` 换算记录区间 `[size*page-size, size*page)`。
- 相关：传入 `StorageAccessor` 的分页查询与迭代方法。

**StorageIterator**
- 角色：遍历回调接口。
- 职责：`iterate(T object)` 对每个命中的对象被回调一次。
- 相关：配合 `StorageAccessor.iterate*` 使用。

**StorageCaseStrategy**
- 角色：数据库标识符大小写策略枚举（LOWER / UPPER / MIXED）。
- 职责：表示列名、表名在目标库中的存放形式。
- 相关：`MyBatisAccessor.getCaseStrategy` 用它统一 `selectMaps` 结果的键大小写。

exception 子包全部为异常：

| 类名 | 职责 |
| --- | --- |
| StorageException | 板块异常根，继承 RuntimeException。 |
| StorageAccessException | 存取异常（读写、类型转换失败）。 |
| StorageConfigurationException | 配置异常（XML、扫描装配失败）。 |
| StorageQueryException | 查询异常（如 `StorageCondition` 值数量不合法）。 |

## 3. 协作关系

一次典型的条件查询按下面顺序流动：

1. 使用方构造 `StorageCondition`（类型 + 条件值）与可选的 `StoragePagination`。
2. 调用实现子项目提供的 `StorageAccessor` 实例，传入 `Class<T>`、索引名与条件。
3. 实现子项目按 `Class<T>` 定位 `StorageMetadata`，把 `ConditionType` 翻译为该存储的原生查询，返回 `Map<K,I>`（主键-索引值）或 `List<T>`；计数与交集/并集走对应 `count*` / `query*` 方法。
4. 大结果集用 `iterate*` + `StorageIterator` 回调遍历；失败统一以 `StorageException` 子类抛出。

契约与实现子项目的对应关系（各实现子项目的细节见各自模块的 MODULE.md）：

| storage-api | berkeley | hibernate | mybatis |
| --- | --- | --- | --- |
| StorageAccessor | BerkeleyAccessor | HibernateAccessor | MyBatisAccessor |
| StorageMetadata | BerkeleyMetadata | HibernateMetadata | MyBatisMetadata |
| 元信息来源 | JE 注解 + `@BerkeleyConfiguration` | JPA 注解（@Id/@Version/@Table.indexes） | MyBatis-Plus 注解 + BaseMapper 接口 |

| storage-api | lucene | elasticsearch | mongo | neo4j |
| --- | --- | --- | --- | --- |
| StorageAccessor | LuceneAccessor | ElasticsearchAccessor | MongoAccessor | Neo4jAccessor |
| StorageMetadata | LuceneMetadata | ElasticsearchMetadata | MongoMetadata | Neo4jMetadata |

各实现的元信息从哪里来，见各模块的 MODULE.md。

## 4. 设计决策

- 访问器以 `Class<T>` 加主键定位对象：全部方法第一参数是 `Class<T>`，对象自身经 `IdentityObject.getId()` 提供主键。理由：代码结构（StorageAccessor.java 的方法签名）。日期：未记录（2026-12-14 扫描确认仍生效）。
- 条件查询以索引名称加条件值表达，不暴露各存储的原生查询语言：`queryIdentities` / `queryInstances` 的入参是索引名 + `StorageCondition`。理由：代码结构（StorageAccessor.java）。日期：未记录（2026-12-14 扫描确认仍生效）。
- 交集与并集统一用 `Map<String,Object>` 字段名-值对表达等值条件组合：`queryIntersection` 为 AND 语义，`queryUnion` 为 OR 语义。理由：代码结构（接口签名与各实现的翻译代码）。日期：未记录（2026-12-14 扫描确认仍生效）。
- 异常统一继承 `StorageException`，细分异常放 `exception` 子包。理由：代码结构（exception 包）。日期：未记录（2026-12-14 扫描确认仍生效）。
