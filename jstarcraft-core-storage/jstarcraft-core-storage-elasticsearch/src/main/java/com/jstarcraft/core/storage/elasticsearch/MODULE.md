# com.jstarcraft.core.storage.elasticsearch 契约（MODULE.md）

> 动这个模块之前阅读。只写长期稳定的内容：核心接口、核心类的职责与关系，仍然生效的设计决策。未处置的问题放同目录的 ISSUES.md。

## 1. 定位与边界

负责：把标注 spring-data-elasticsearch 注解的实体接入 `StorageAccessor` 契约——CRUD 委托给 `SimpleElasticsearchRepository`，条件查询直接用 elasticsearch 原生 `QueryBuilders` 组装。
不负责：索引与映射的创建（使用方在装配期自行 `indexOps` 建索引、`putMapping`）；`ElasticsearchOperations` 模板与客户端连接的构建；主代码不引用 javassist，运行时生成 JSON 转换器的用法当前只存在于测试侧 `converter` 包。

## 2. 核心接口与核心类

**ElasticsearchAccessor**
- 角色：`StorageAccessor` 的 Elasticsearch 实现，本模块唯一起点。
- 职责：构造时为每个实体类创建 `ElasticsearchMetadata`，并用 `ElasticsearchRepositoryFactory.getEntityInformation` 构造 `SimpleElasticsearchRepository` 存入按类索引的仓储表；CRUD（`getInstance`/`createInstance`/`updateInstance`/`deleteInstance`）走仓储的 `findById`/`save`/`deleteById`/`delete`；条件查询走 `NativeSearchQueryBuilder` + `QueryBuilders`（term/range/bool，交集 `must`、并集 `should`、In 为 should 组合）；`countIntersection`/`countUnion` 直接用 `ElasticsearchOperations.count`；`iterate` 系列复用对应 query 方法逐个回调。
- 相关：依赖 spring-data-elasticsearch 的仓储工厂、仓储与模板；元数据来自 `ElasticsearchMetadata`。

**ElasticsearchMetadata**
- 角色：单个实体类的 `StorageMetadata`。
- 职责：要求实体标注 `@Document`，取 `indexName` 作为 ORM 名称（缺省用类名首字母小写）；遍历非静态非 transient 字段，`@Id` 定主键、`@Field` 入索引名集合、`@Version` 定版本字段（版本字段不进字段表）。
- 相关：由 `ElasticsearchAccessor` 构造；自身不参与查询构造，仅 `getPrimaryName` 被 `maximumIdentity`/`minimumIdentity` 用于排序字段。

## 3. 协作关系

1. 使用方构建 `ElasticsearchOperations`（如 `ElasticsearchRestTemplate` 包着 `RestHighLevelClient`），为实体建索引和映射，然后构造 `ElasticsearchAccessor`。
2. `ElasticsearchAccessor` 构造：`new ElasticsearchMetadata(ormClass)` 解析注解；`ElasticsearchRepositoryFactory(template)` 为每个类生成 `SimpleElasticsearchRepository`。
3. 一次 `queryIdentities`/`queryInstances`：按 `ConditionType` 映射为 `matchAllQuery`/`rangeQuery`/`termQuery`/bool 组合 → `FetchSourceFilter` 限定返回字段 → 仓储 `search` → 反射读取字段组装主键→值映射或对象列表。
4. `maximumIdentity`/`minimumIdentity`：按主键字段 `SortBuilders.fieldSort` 降序/升序取第一页第一条的 id。

测试侧协作（`converter` 包，位于测试源码）：`EncodeJsonProxy`/`DecodeJsonProxy` 用 javassist 在运行时生成继承 `AbstractConverter<F,T>`、实现 Spring `Converter` 的类（类名后缀 `_ENCODE_CONVERTER`/`_DECODE_CONVERTER`），方法体分别是 `JsonUtility.object2String` 与 `JsonUtility.string2Object`；生成的转换器经 `ElasticsearchCustomConversions` 注册进 `MappingElasticsearchConverter`。

## 4. 设计决策

1. CRUD 复用 spring-data-elasticsearch 的仓储层（`SimpleElasticsearchRepository`），条件检索绕过仓储抽象直接用原生 `QueryBuilders` 拼查询。依据：ElasticsearchAccessor 构造函数与各查询方法的实现。日期：未记录（2026-12-14 扫描确认仍生效）。
2. 实体契约直接采用 spring-data-elasticsearch 注解（`@Document`/`@Id`/`@Version`/`@Field`），本模块不定义自有注解。依据：ElasticsearchMetadata 构造函数与测试实体 MockObject。日期：未记录（2026-12-14 扫描确认仍生效）。
3. javassist 用于运行时生成实现 `Converter` 泛型接口的 JSON 编解码类（解决泛型接口的直接实现问题）；该用法当前只出现在测试代码，主代码未引用 javassist。依据：pom 依赖声明、测试 converter 包源码与包内 `javassist.txt` 笔记链接。日期：未记录（2026-12-14 扫描确认仍生效）。

本模块所属子项目的定位、依赖与构建见 [PROJECT.md](../../../../../../../../PROJECT.md)。
