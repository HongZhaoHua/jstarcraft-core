# com.jstarcraft.core.storage.mongo 契约（MODULE.md）

> 动这个模块之前阅读。只写长期稳定的内容：核心接口、核心类的职责与关系，仍然生效的设计决策。未处置的问题放同目录的 ISSUES.md。

## 1. 定位与边界

负责：把标注 spring-data-mongodb 注解的实体接入 `StorageAccessor` 契约，全部数据访问经 `MongoTemplate` 完成；集合名取自 `@Document(collection)`，主键统一映射为 MongoDB 的 `_id`。
不负责：`MongoClient`/`MongoTemplate` 的构建与连接管理；集合与索引的创建；`ConditionType.Like` 之外未覆盖的检索语义由调用方自行处理。

## 2. 核心接口与核心类

**MongoAccessor**
- 角色：`StorageAccessor` 的 MongoDB 实现，使用方的操作入口，也是 `jstarcraft-core-transaction` 的事务管理基础。
- 职责：为每个实体类维护一张 `MongoMetadata`；CRUD 用 `MongoTemplate` 的 `findById`/`insert`/`save`/`remove`；条件查询把 `StorageCondition` 映射为 `Criteria`（Between 为 gte+lte、Higher 为 gt、Lower 为 lt、In 为 in、Unequal 为 ne），查询前把主键字段名替换为 `_id`；交集用 `andOperator`、并集用 `orOperator`；分页用 `skip`/`limit`；遍历用 `template.stream` 的 `CloseableIterator`；另提供 `update(clazz, query, update)` 扩展方法走 `updateMulti` 返回修改数。
- 相关：依赖 `MongoTemplate`；元数据来自 `MongoMetadata`。

**MongoMetadata**
- 角色：单个实体类的 `StorageMetadata`。
- 职责：要求实体标注 `@Document`，取 `collection` 作为 ORM 名称（缺省用类名首字母小写）；遍历非静态非 transient 字段，`@Id` 定主键、`@Indexed` 入索引名集合、`@Version` 定版本字段（版本字段不进字段表）；常量 `mongoId = "_id"` 是主键在 MongoDB 侧的落地名；静态 `mongoTypes` 集合登记 MongoDB 原生支持的原子类型（布尔/数值/字符/时间）。
- 相关：由 `MongoAccessor` 构造；`getOrmName` 被访问器用作集合名。

其余类按"类名 — 一句话职责"列表（schema 包）：

| 类 | 职责 |
| --- | --- |
| schema.MongoXmlHandler | `NamespaceHandlerSupport`，注册 `<configuration>` 解析器 |
| schema.MongoXmlParser | `AbstractBeanDefinitionParser`，扫描 `<package>`/`<class>` 收集带 `@Document` 的实体并委托工厂 |
| schema.MongoAccessorFactory | `FactoryBean<MongoAccessor>`，单例，注入 `classes` 与 `template` |

## 3. 协作关系

1. 使用方构建 `MongoClient` 与 `MongoTemplate`，构造 `MongoAccessor`；或经 Spring XML `<mongo:configuration template="...">` 由 `MongoAccessorFactory` 装配。
2. 写入：`createInstance` → `template.insert(object, ormName)`；更新 → `template.save`；删除 → `template.remove`（按 `_id` 条件或按对象），返回 `DeleteResult` 的删除数判定成败。
3. 查询：`queryInstances`/`queryIdentities` 按 `ConditionType` 构造 `Criteria`，主键名替换为 `_id`；`queryIdentities` 直接用 `getCollection(ormName).find(query.getQueryObject())` 游标读取 `_id` 与目标字段的原文档值；结构化查询（交集/并集）由 `andOperator`/`orOperator` 组合。
4. 遍历：`iterate` 系列经 `template.stream` 打开 `CloseableIterator`，逐对象回调 `StorageIterator.iterate`，用完关闭。
5. 事务：`jstarcraft-core-transaction` 的 `MongoTransactionManager` 在 `MongoAccessor` 之上实现事务管理。

## 4. 设计决策

1. 实体主键统一落到 MongoDB 的 `_id`：查询构造前把元数据里的主键名替换为 `mongoId` 常量，保证与 Mongo 文档主键对齐。依据：MongoAccessor 各查询方法的名称替换逻辑与 MongoMetadata.mongoId。日期：未记录（2026-12-14 扫描确认仍生效）。
2. `queryIdentities` 不经实体反序列化，直接以 `Document` 游标读取 `_id` 与索引字段的原始值，减少一次对象映射。依据：MongoAccessor.queryIdentities 使用 `getCollection(...).find(...)` 的实现。日期：未记录（2026-12-14 扫描确认仍生效）。
3. 装配提供 Spring XML 命名空间（`http://www.jstarcraft.com/core/storage/mongo`），主代码不使用 `@Component` 注解装配。依据：schema 包三件套与 `META-INF/spring.handlers`。日期：未记录（2026-12-14 扫描确认仍生效）。
4. 实体契约直接采用 spring-data-mongodb 注解（`@Document`/`@Id`/`@Indexed`/`@Version`），本模块不定义自有注解。依据：MongoMetadata 构造函数。日期：未记录（2026-12-14 扫描确认仍生效）。

本模块所属子项目的定位、依赖与构建见 [PROJECT.md](../../../../../../../../PROJECT.md)。
