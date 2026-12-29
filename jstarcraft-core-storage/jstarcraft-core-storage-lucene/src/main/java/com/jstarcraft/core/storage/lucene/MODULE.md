# com.jstarcraft.core.storage.lucene 契约（MODULE.md）

> 动这个模块之前阅读。只写长期稳定的内容：核心接口、核心类的职责与关系，仍然生效的设计决策。未处置的问题放同目录的 ISSUES.md。

## 1. 定位与边界

负责：把标注 `@LuceneConfiguration` 及 `@LuceneIndex`/`@LuceneSort`/`@LuceneStore` 的实体对象与 Lucene `Document` 互相转换；在进程内 `LuceneEngine` 上提供 `StorageAccessor` 的增删查改、条件检索、分页、计数与遍历，写入近实时可见，并可合并到磁盘目录。
不负责：远程或分布式索引（只有本进程能写）；`LuceneAccessor` 构造时未注册的实体；Lucene 以外的查询语言（包内 `search.txt` 只是算法参考链接，无代码）。

## 2. 核心接口与核心类

**LuceneAccessor**
- 角色：`StorageAccessor` 的 Lucene 实现，使用方的操作入口。
- 职责：为每个实体类维护一张 `LuceneMetadata`；把 `StorageCondition`/`StoragePagination` 翻译成 Lucene `Query`（经 `IndexConverter.query`，交集用 `Occur.MUST`、并集用 `Occur.SHOULD` 组合），调用 `LuceneEngine` 检索后用 `LuceneMetadata.decodeDocument` 还原对象；`queryIdentities` 按字段名前缀从有序字段表截取主键与索引值。
- 相关：依赖 `LuceneEngine`、`IdConverter`；构造时经 `CodecDefinition.instanceOf(classes)` 建立 `LuceneContext`。

**LuceneEngine**
- 角色：文档读写、检索与并发控制的引擎，实现 `AutoCloseable`。
- 职责：守护读写隔离——写操作（create/update/deleteDocument）经自旋信号量互斥（semaphore 为负表示写中），读操作计数共享；读路径持 `readLock`，检索前若 `isChanged()` 则重建 `LuceneSearcher`；`mergeManager()` 把瞬时段合并进持久目录；`close()` 合并后关闭两个管理器。
- 相关：组合 `TransienceManager`、`PersistenceManager`、`LuceneSearcher`。

**LuceneManager**
- 角色：两个段管理器的公共接口。
- 职责：抽象 `isChanged()`、`getReader()`、`getWriter()`、`getDirectory()` 与 `getCollector(LeafReaderContext, LeafCollector)`；`getCollector` 是实时过滤的挂载点。
- 相关：由 `TransienceManager`、`PersistenceManager` 实现。

**TransienceManager**（包私有）
- 角色：内存增量段管理器，目录为 `ByteBuffersDirectory`。
- 职责：维护 createdIds/updatedIds/deletedIds（fastutil 映射）；写入时给文档附加 `_id`（`BinaryDocValuesField`）与 `_version`（当前毫秒，`NumericDocValuesField`）；`getReader()` 变更后 flush 并重开 `DirectoryReader`；按 id 哈希分桶的 `HashLockable`（1000 桶）细化同 id 并发。
- 相关：由 `LuceneEngine` 创建、替换；删除集合与版本映射被 `PersistenceManager.mergeManager` 使用。

**PersistenceManager**（包私有）
- 角色：磁盘持久段管理器，目录为 `FSDirectory`。
- 职责：`mergeManager()` 以 `_id` 为 Term 删除旧文档后 `addIndexes` 合并瞬时目录；挂载 `TransienceManager` 期间（`setManager`）在 `getCollector` 中继续过滤已被瞬时段覆盖或删除的持久文档；`getReader()` 跟进 `DirectoryReader.openIfChanged`。
- 相关：由 `LuceneEngine` 创建；`setManager`/`mergeManager` 由 `LuceneEngine.mergeManager` 按序驱动。

**LuceneSearcher**（包私有）
- 角色：继承 `IndexSearcher` 的实时搜索器。
- 职责：在 `MultiReader(transience, persistence)` 上搜索；重载 `search`，让每个 Leaf 依次经过持久、瞬时两个管理器的 `getCollector` 过滤命中文档；`count` 展开恒分查询后统计命中数。
- 相关：由 `LuceneEngine` 在段变更后重建。

**LuceneMetadata**
- 角色：单个实体类的 `StorageMetadata` 兼编解码器。
- 职责：解析 `@LuceneConfiguration(id)` 确定主键；维护 field→（反射 Field, IndexConverter/SortConverter/StoreConverter）三张映射；`encodeDocument` 依次遍历 index/sort/store 三类字段生成 `IndexableField`，`decodeDocument` 遍历 store 字段还原对象；内部保留 `_id`、`_version` 两个保留字段名常量。
- 相关：由 `LuceneAccessor` 创建；转换器取自 `LuceneContext`。

**LuceneContext**
- 角色：转换器注册表与实体反射缓存（"搜索上下文"）。
- 职责：静态 EnumMap 按 codec 子项目的 `Specification` 登记九种 index/sort/store 转换器；解析 `CodecDefinition` 的每个 `ClassDefinition`，按字段注解生成三张 field→converter 表，注解的 `clazz` 属性可覆盖默认选择；`getInstance` 经 `ClassDefinition` 创建实体实例。
- 相关：被 `LuceneAccessor`、`LuceneMetadata`、`ObjectIndexConverter` 等嵌套转换器使用。

**IdConverter / JsonIdConverter**
- 角色：主键到字符串的转换接口及其唯一实现（`converter.id` 子包）。
- 职责：`JsonIdConverter.convert` 用 `JsonUtility.object2String` 把主键序列化为 `LuceneEngine` 的文档键。
- 相关：`LuceneAccessor` 构造注入；Spring XML 中以 `<bean>` 定义后由 `<lucene:configuration converter="...">` 引用。

其余类型按"类名 — 一句话职责"列表：

| 类 | 职责 |
| --- | --- |
| annotation.LuceneConfiguration | 类级注解，属性 `id` 指定主键字段，缺省抛 `IllegalArgumentException` |
| annotation.LuceneIndex | 字段注解：参与索引；`analyze` 是否分词，`positive`/`negative` 词向量，`clazz` 指定转换器 |
| annotation.LuceneSort | 字段注解：参与排序，`clazz` 指定转换器 |
| annotation.LuceneStore | 字段注解：参与存储，`clazz` 指定转换器 |
| annotation.LuceneTerm | 词向量注解：`frequency`/`position`/`offset` 三开关 |
| converter.IndexConverter | 生成索引字段；default `query` 按 `ConditionType` 生成 `Query`，不支持时抛 `UnsupportedOperationException` |
| converter.SortConverter | 生成排序字段；default `sort` 生成 `Sort` |
| converter.StoreConverter | 存储字段双向转换：`encode` 产出 path→field 有序表，`decode` 从有序表还原 |
| schema.LuceneXmlHandler | `NamespaceHandlerSupport`，注册 `<configuration>` 解析器 |
| schema.LuceneXmlParser | `AbstractBeanDefinitionParser`，扫描 `<package>`/`<class>` 收集带 `@LuceneConfiguration` 的实体并委托工厂 |
| schema.LuceneAccessorFactory | `FactoryBean<LuceneAccessor>`，单例 |

### 四类转换器实现（按 Specification 分派，见 LuceneContext 静态表）

| Specification | index（converter.index） | sort（converter.sort） | store（converter.store） |
| --- | --- | --- | --- |
| NUMBER | NumberIndexConverter | NumberSortConverter | NumberStoreConverter |
| STRING | StringIndexConverter | StringSortConverter | StringStoreConverter |
| BOOLEAN | BooleanIndexConverter | BooleanSortConverter | BooleanStoreConverter |
| INSTANT | InstantIndexConverter | InstantSortConverter | InstantStoreConverter |
| ENUMERATION | EnumerationIndexConverter | EnumerationSortConverter | EnumerationStoreConverter |
| ARRAY | ArrayIndexConverter | ArraySortConverter | ArrayStoreConverter |
| COLLECTION | CollectionIndexConverter | CollectionSortConverter | CollectionStoreConverter |
| MAP | MapIndexConverter | MapSortConverter | MapStoreConverter |
| OBJECT | ObjectIndexConverter | ObjectSortConverter | ObjectStoreConverter |

id 类别不按 Specification 分派：`IdConverter` 由使用方整体注入一个实例（仓库内默认 `JsonIdConverter`）。

## 3. 协作关系

按一次"创建并查询对象"的过程：

1. 启动：构造 `LuceneEngine`（`Supplier<IndexWriterConfig>` + 磁盘目录 `Path`）；构造 `LuceneAccessor` 时由 `CodecDefinition` → `LuceneContext` 解析全部实体的字段注解，每个类生成一张 `LuceneMetadata`。
2. 写入：`createInstance` → `IdConverter` 序列化主键 → `LuceneMetadata.encodeDocument` 生成 `IndexableField` → `LuceneEngine.createDocument`（写锁）→ `TransienceManager` 记录 createdIds、附加 `_id`/`_version` 并 `addDocument`。
3. 检索：`queryInstances`/`queryIntersection`/`queryUnion` 先由 `IndexConverter.query` 组装 `Query` → `LuceneEngine.retrieveDocuments`（读锁，段变更则重建 `LuceneSearcher`）→ `LuceneSearcher` 在 `MultiReader` 上搜索并经两个管理器的 `getCollector` 过滤 → `LuceneMetadata.decodeDocument` 还原对象。
4. 合并：`LuceneEngine.mergeManager()` 换入新的 `TransienceManager`，`PersistenceManager` 按 `_id` 删除旧文档、`addIndexes` 合并瞬时目录后解除挂载。

## 4. 设计决策

1. 采用"内存瞬时段 + 磁盘持久段"双目录结构，读取用 `MultiReader` 合并，`mergeManager()` 显式落盘。理由：代码与笔记中未说明，结构见 LuceneEngine 的组合与 `mergeManager` 实现。日期：未记录（2026-12-14 扫描确认仍生效）。
2. 写入附加毫秒级 `_version`，搜索不删旧文档，而是重载 `LeafCollector` 按 createdIds/updatedIds/deletedIds 与版本号过滤，使瞬时段的变更近实时可见。依据：TransienceManager/PersistenceManager 的 `getCollector` 与 LuceneSearcher 的 `search` 重载。日期：未记录（2026-12-14 扫描确认仍生效）。
3. 对象与 `Document` 的编解码建立在 codec 子项目的 `CodecDefinition`/`Specification` 之上；字段按 index/sort/store 三类注解独立声明，默认转换器按 `Specification` 静态分派，注解 `clazz` 属性可覆盖。依据：LuceneContext 静态块、`parse` 方法与 LuceneAccessor 构造函数。日期：未记录（2026-12-14 扫描确认仍生效）。
4. 主键在引擎层以 `IdConverter` 序列化后的字符串作为文档唯一键，同一键重复写入即更新。依据：LuceneAccessor 的 create/update/delete 与 TransienceManager 的 `updateDocument(Term)`。日期：未记录（2026-12-14 扫描确认仍生效）。

本模块所属子项目的定位、依赖与构建见 [PROJECT.md](../../../../../../../../PROJECT.md)。
