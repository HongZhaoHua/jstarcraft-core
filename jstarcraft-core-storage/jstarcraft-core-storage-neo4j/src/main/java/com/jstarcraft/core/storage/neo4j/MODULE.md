# com.jstarcraft.core.storage.neo4j 契约（MODULE.md）

> 动这个模块之前阅读。只写长期稳定的内容：核心接口、核心类的职责与关系，仍然生效的设计决策。未处置的问题放同目录的 ISSUES.md。

## 1. 定位与边界

负责：把 neo4j-ogm 会话管理的 `@NodeEntity` 节点实体与 `@RelationshipEntity` 关系实体接入 `StorageAccessor` 契约；CRUD 走 `Session` 的 load/save/delete，条件检索与计数走拼接的 Cypher。
不负责：`SessionFactory` 与图库连接的构建；`@NodeEntity` 与 `@RelationshipEntity` 之外的类（构造时从 `persistentEntities` 过滤）；Neo4j-OGM 已覆盖之外的图遍历语义。

## 2. 核心接口与核心类

**Neo4jAccessor**
- 角色：`StorageAccessor` 的 Neo4j 实现，使用方的操作入口。
- 职责：构造时从 `factory.metaData().persistentEntities()` 过滤出带 `@NodeEntity` 或 `@RelationshipEntity` 的类，为每个类建 `Neo4jMetadata`，并按元数据预生成三类 CQL 模板（按主键删除、最大主键、最小主键）缓存到按类索引的 Map；CRUD 用 `Session.load`/`save`/`delete`（按 id 删除走预生成 CQL）；条件查询按 `ConditionType` 追加 WHERE 片段（Between/Equal/Higher/Lower/Unequal/In）拼出 CQL，参数以 `{序号}` 占位传入 `Session.query`；交集/并集/计数/遍历统一走私有 `iterate`/`count`（`AND`/`OR` 两种操作符），分页拼 `SKIP`/`LIMIT`。
- 相关：依赖 neo4j-ogm 的 `SessionFactory` 与 `Session`；元数据来自 `Neo4jMetadata`；查询结果经 `ConversionUtility.convert` 回转字段类型。

**Neo4jMetadata**
- 角色：单个实体类（节点或关系）的 `StorageMetadata`。
- 职责：要求实体标注 `@NodeEntity` 或 `@RelationshipEntity`（两者同时标注抛 `IllegalArgumentException`），ORM 名称取 label/type（缺省用类名）；遍历非静态非 transient 字段，neo4j-ogm 的 `@Id` 定主键、`@Index` 入索引名集合；`getVersionName` 无字段来源，恒为 null。
- 相关：由 `Neo4jAccessor` 构造；`getOrmName`/`getPrimaryName`/`getPrimaryClass` 参与预生成 CQL。

## 3. 协作关系

1. 使用方构建 `SessionFactory`（指定实体扫描包），构造 `Neo4jAccessor`；accessor `openSession` 得到内部 `Session`，并从 OGM 元数据发现实体、预生成 CQL 模板。
2. 写入：`createInstance`/`updateInstance` → `Session.save`；删除 → 按 id 走预生成 `MATCH ... DELETE` CQL，按对象走 `Session.delete`。
3. 检索：`queryInstances`/`queryIdentities` 按 `ConditionType` 组装 WHERE 片段 → `Session.query`/`queryForObject` → `queryIdentities` 把返回的 key/value 经 `ConversionUtility.convert` 转成字段声明类型后组装映射。
4. 结构化查询与计数：`queryIntersection`/`countIntersection` 走 `AND` 链式条件，`queryUnion`/`countUnion` 走 `OR` 链式条件，`iterate` 系列复用同一 CQL 逐个回调 `StorageIterator.iterate`。
5. 每个操作结束（finally）都调用 `Session.clear()` 丢弃 OGM 一级缓存。

测试侧建模（测试源码 `MockNode`/`MockRelation`）：`MockNode` 用 `@NodeEntity` + `@Id` 包装类型主键；`MockRelation` 用 `@RelationshipEntity` + `@Id @GeneratedValue` 主键，并以 `@StartNode`/`@EndNode` 持有两个 `MockNode`，说明本模块把关系实体也当作可独立增删查改的实体。

## 4. 设计决策

1. 条件检索不走 OGM 的实体 API，而是预生成模板 + 运行时拼接原生 Cypher，参数化占位传入。依据：Neo4jAccessor 的 CQL 常量与 `queryIdentities`/`iterate`/`count` 的拼接实现。日期：未记录（2026-12-14 扫描确认仍生效）。
2. 每次操作后在 finally 中 `Session.clear()`，保证长生命周期 Session 不残留一级缓存。依据：Neo4jAccessor 所有公开方法的 finally 块。日期：未记录（2026-12-14 扫描确认仍生效）。
3. 实体发现基于 `SessionFactory` 的 `persistentEntities` 而非外部传入类集合（storage 家族中其它访问器均为构造传类集合）。依据：Neo4jAccessor 构造函数与 Neo4jAccessorTestCase 装配方式。日期：未记录（2026-12-14 扫描确认仍生效）。
4. 节点与关系实体共用同一套元数据与访问逻辑，关系实体通过 `@StartNode`/`@EndNode` 关联节点。依据：Neo4jMetadata 构造函数与测试 MockRelation。日期：未记录（2026-12-14 扫描确认仍生效）。

本模块所属子项目的定位、依赖与构建见 [PROJECT.md](../../../../../../../../PROJECT.md)。
