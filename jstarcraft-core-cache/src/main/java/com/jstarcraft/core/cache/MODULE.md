# com.jstarcraft.core.cache 契约（MODULE.md）

> 动这个模块之前阅读。只写长期稳定的内容：核心接口、核心类的职责与关系，仍然生效的设计决策。未处置的问题放同目录的 ISSUES.md。

## 1. 定位与边界

- 负责 `IdentityObject` 实例的 Cache-As-SoR 管理：注解元数据校验、实体与区域两类缓存的并发读写与索引维护、可插拔内存淘汰与持久化策略、Javassist 变更拦截及 Spring XML 装配。
- 不负责底层存储访问实现（由 `jstarcraft-core-storage-api` 的 `StorageAccessor` 提供）与跨节点分布式缓存同步。子项目概览见 [PROJECT.md](../../../../../../../PROJECT.md)。

## 2. 核心接口与核心类

**CacheService**
- 角色：缓存模块顶层入口与生命周期协调者，实现 `CacheMonitor`。
- 职责：校验并注册缓存类型 `CacheInformation`；`start()`/`stop()` 以 `LifecycleState` 原子切换并启停全部内存与持久策略；按 `Unit` 懒创建并返回 `EntityManager`/`RegionManager`。
- 相关：持有 `StorageAccessor`、`TransienceStrategy` 与 `PersistenceStrategy` 映射；由 `CacheServiceFactory` 托管到 Spring 生命周期。

**CacheInformation**
- 角色：缓存类的不可变反射元数据描述。
- 职责：校验具体类实现 `IdentityObject`、标注 `@CacheConfiguration` 且具备无参构造器；守护 `Unit.REGION` 有且仅有一个索引且全部索引字段为 `Comparable` 的不变量；读取索引值并预反序列化 `@CacheChange` 方法的触发返回值集合。
- 相关：由 `CacheService` 构造，供 `EntityCacheManager`、`RegionCacheManager`、`JavassistProxy` 与各 `PersistenceManager` 共享。

**EntityCacheManager**
- 角色：`EntityManager` 与 `ProxyManager` 的实体单位实现（`Unit.ENTITY`）。
- 职责：以主键 `K` 为主、任意数量索引为辅（提供索引到主键集合的查询）；通过 `idLocks` 与按序获取的 `indexLocks` 协调内存实例、索引映射与持久层，并将返回对象经字节码代理包装。
- 相关：组合 `TransienceManager`（存对象与各索引）、`PersistenceManager` 与 `JavassistEntityProxy`。

**RegionCacheManager**
- 角色：`RegionManager` 与 `ProxyManager` 的区域单位实现（`Unit.REGION`）。
- 职责：以单一索引为主、主键为辅（提供索引到对象集合的整体加载与查询）；通过 `WeakElementManager` 复用弱引用代理实例，按索引将 `Map<K, TransienceElement>` 交由 `TransienceManager` 淘汰。
- 相关：组合 `WeakElementManager`、索引 `TransienceManager`、`PersistenceManager` 与 `JavassistRegionProxy`。

**JavassistProxy**
- 角色：`ProxyTransformer` 的抽象基类，派生 `JavassistEntityProxy` 与 `JavassistRegionProxy`。
- 职责：使用 Javassist 动态生成 `<原类>_PROXY` 子类（实现 `ProxyObject`），复制实例字段；重写非 `private/static/final` 方法，对标注 `@CacheChange` 的方法在执行后按返回值匹配触发 `ProxyManager.modifyInstance(this)`（索引不可变，不修改索引）。
- 相关：回调缓存管理器的 `modifyInstance` 通知持久层更新，依赖 `CacheInformation` 获取方法变更值集合。

**PersistenceElement**
- 角色：异步持久化待写操作的状态机单元。
- 职责：封装 `CREATE`/`UPDATE`/`DELETE` 与对象引用，通过 `modify` 合并同一主键的连续操作（`CREATE→DELETE` 标记忽略，`DELETE→CREATE` 转为 `UPDATE`，非法序列抛 `CacheOperationException`）。
- 相关：由 `QueuePersistenceManager` 与 `SchedulePersistenceManager` 配合读写锁维护待落库视图。

### 其余接口与类

| 名称 | 职责 |
| --- | --- |
| `CacheManager` / `EntityManager` / `RegionManager` | 监控统计基接口及面向业务方的实体/区域缓存操作契约 |
| `CacheIndex` / `CacheObjectFactory` / `CacheMatcher` / `CacheMonitor` | 不可变索引键值（`Comparable`）、缺失创建工厂、匹配器与 JMX 监控接口 |
| `CacheConfiguration` / `CacheChange` / `CacheAccessor` | 声明缓存单位/索引/策略、标记变更触发方法与返回值、标注管理器字段注入 |
| `TransienceStrategy` / `TransienceManager` / `TransienceMonitor` | 内存策略、容器与淘汰通知接口（`AbstractTransienceStrategy` 为基类） |
| `DelayedTransienceStrategy` / `DelayedTransienceManager` / `DelayedHashMap` | 基于分段桶与 `SensitivityQueue` 轮转清理的定时内存策略 |
| `LeastRecentlyUsedTransienceStrategy` / `LeastRecentlyUsedTransienceManager` | 基于 `ConcurrentLinkedHashMap` 的 LRU 内存策略 |
| `UserDefinedTransienceStrategy` / `UserDefinedTransienceManager` | 基于 `ConcurrentHashMap` 的无淘汰自定义内存策略 |
| `WeakElementManager` / `TransienceElement` | 基于 `WeakHashMap` 与读写锁的弱引用元素池，供区域缓存去重与代理转换 |
| `PersistenceStrategy` / `PersistenceManager` / `PersistenceMonitor` | 持久化策略、管理器与操作回调接口（`AbstractPersistenceStrategy` 为基类） |
| `PromptPersistenceStrategy` / `PromptPersistenceManager` | 同步立即写库策略，加读写锁并复制 `ThreadLocal` 副本后写入 `StorageAccessor` |
| `QueuePersistenceStrategy` / `QueuePersistenceManager` | 每类型独立后台线程与阻塞队列异步落库，查询时合并未落库 `elements` |
| `SchedulePersistenceStrategy` / `SchedulePersistenceManager` | 基于 `CronExpression` 定时切换双缓冲（`oldElements`/`newElements`）批量落库 |
| `CacheXmlHandler` / `CacheXmlParser` / `CacheServiceFactory` / `CacheAccessorProcessor` | 解析 `http://www.jstarcraft.com/core/cache` 的 `configuration`，注册并启停 `CacheService`，按泛型参数注入 `@CacheAccessor` 字段 |
| `CacheException` 及其 5 个子类 | 模块运行时异常体系（配置、标识、索引、操作、代理异常） |

## 3. 协作关系

1. 装配启动：Spring 解析 `<cache:configuration>`，`CacheXmlParser` 注册 `CacheServiceFactory` 与 `CacheAccessorProcessor`；初始化时 `CacheServiceFactory.afterPropertiesSet()` 构造并 `start()` `CacheService`，启动所有内存与持久策略；`CacheAccessorProcessor` 为 Bean 的 `@CacheAccessor` 字段按泛型类型注入 `EntityManager` 或 `RegionManager`。
2. 读取加载：调用 `EntityManager.getInstance/loadInstance` 或 `RegionManager.getInstances/getInstance` 时，先查内存，未命中则经 `PersistenceManager` 查询（异步策略合并未落库元素）或经 `CacheObjectFactory` 创建并持久化，再由 `JavassistProxy.transform()` 生成代理对象放入内存。
3. 变更落库：业务调用代理对象的 `@CacheChange` 方法，返回值匹配后代理回调 `modifyInstance` -> `PersistenceManager.updateInstance`；写入 `StorageAccessor` 前先对原对象加锁并复制到 `ThreadLocal` 快照实例。容器销毁时 `CacheServiceFactory.destroy()` 停止策略并刷空待写队列。

## 4. 设计决策

- **Cache-As-SoR 与实体/区域双单位**：实体以主键为主、支持多索引且仅提供索引到主键查询；区域以单一索引为主、按索引整批加载并用 `WeakElementManager` 维持弱引用复用。理由：分别匹配按主键访问与按分组整体访问的场景（出处：`cache.txt`、`EntityManager.java`、`RegionManager.java`）。日期：未记录（2026-12-14 扫描确认仍生效）。
- **标识与索引不可变且必须 `Comparable`**：标识与索引字段强制实现 `Comparable`（基本类型按包装类校验），字节码代理不负责索引变更。理由：配合排序锁控制锁粒度并适应分布式需要（出处：`cache.txt`、`CacheInformation.java`）。日期：未记录（2026-12-14 扫描确认仍生效）。
- **写库前使用 `ThreadLocal` 快照副本**：`Prompt`/`Queue`/`Schedule` 持久化管理器在调用 `StorageAccessor` 写入前均对缓存对象加锁并执行 `ReflectionUtility.copyInstance` 到线程本地副本。理由：代码与笔记中未说明（出处：`PromptPersistenceManager.java`、`QueuePersistenceManager.java`、`SchedulePersistenceManager.java`）。日期：未记录（2026-12-14 扫描确认仍生效）。
- **Javassist 子类字节码代理与 `@CacheChange` 显式标记**：仅当标注 `@CacheChange` 的方法执行且返回值命中配置集合时触发 `modifyInstance`。理由：代码与笔记中未说明（出处：`JavassistProxy.java`、`JavassistEntityProxy.java`、`JavassistRegionProxy.java`）。日期：未记录（2026-12-14 扫描确认仍生效）。
