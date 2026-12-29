# com.jstarcraft.core.resource 契约（MODULE.md）

> 动这个模块之前阅读。只写长期稳定的内容：核心接口、核心类的职责与关系，仍然生效的设计决策。未处置的问题放同目录的 ISSUES.md。

## 1. 定位与边界

归属子项目：[jstarcraft-core-resource-api](../../../../../../../PROJECT.md)。本模块（含子包）负责静态配置资源的注解元数据解析、路径读取、主键与单值/多值索引构建、读写锁并发保护、热重载观察者同步更新及 Spring XML 装配。不负责具体文件格式的反序列化解析——`com.jstarcraft.core.resource.format` 包拆分在 7 个 jar 中，本模块仅定义 `FormatAdapter` 接口，具体实现由 6 个格式子项目提供；也不负责文件变更侦测调度（由外部调用 `ResourceStorage.loadManager(Class<?>)` 触发重载）。

## 2. 核心接口与核心类

**ResourceStorage**
- 角色：多资源类型仓储门面。
- 职责：维护 `ConcurrentHashMap<Class<?>, ResourceManager<?, ?>>`；经静态工厂 `instanceOf(Collection<Class<?>>, FormatAdapter, PathAdapter)` 逐类型创建 `ResourceManager` 并调用 `loadManager(Class<?>)` 装载；对外暴露 `getManager(Class<?>)`、`getDefinitions()` 与重载入口 `loadManager(Class<?>)`。
- 相关：聚合多个 `ResourceManager`，由 `ResourceStorageFactory` 暴露为 Spring 单例 Bean。

**ResourceManager**
- 角色：单资源类型的内存仓库与可观察主体（继承 `java.util.Observable`）。
- 职责：依据 `@ResourceConfiguration` 的 `prefix + clazz.getSimpleName() + suffix` 拼接资源地址，经 `PathAdapter` 与 `FormatAdapter` 加载实例；以 `ReentrantReadWriteLock` 和 `AtomicBoolean state` 守护并发读与重载状态；守护主键非空且唯一、唯一索引无冲突、按 `Comparator` 排序等不变量；重载完成后调用 `notifyObservers()`；提供 `getInstance`、`getInstances`、`hasKey`、`getAll`、`getIndexes`、`getSingle`、`getMultiple` 查询。
- 相关：组合 `FormatAdapter`、`PathAdapter`、`PropertyAccessor`；通知 `ResourceMonitor`；由 `ResourceStorage` 管理。

**ResourceMonitor**
- 角色：字段级资源变更观察者（实现 `java.util.Observer`）。
- 职责：持有目标 Bean、目标 `Field`、资源类、主键、`necessary` 标记与可选 `PropertyDescriptor`；在 `update(Observable, Object)` 中按主键查询新实例，直接写回字段或通过 getter/字段读取指定属性值后写回；`necessary=true` 且实例缺失时抛 `StorageException`。
- 相关：由 `ResourceAccessorProcessor` 创建并注册到 `ResourceManager`。

**FormatAdapter**（`format` 子包）
- 角色：资源格式反序列化扩展点接口。
- 职责：声明 `<E> Iterator<E> iterator(Class<E> clazz, InputStream stream)`，将输入流解析为资源对象迭代器。
- 相关：由 6 个格式子项目在同包下实现，被 `ResourceManager.load()` 调用。

**PathAdapter**（`path` 子包）
- 角色：资源路径读取扩展点接口。
- 职责：声明 `InputStream getStream(String path) throws Exception`，屏蔽存储介质差异。
- 相关：内置 `ClassPathAdapter`、`HttpPathAdapter`、`IoPathAdapter`、`ZipPathAdapter`，被 `ResourceManager.load()` 调用。

**PropertyAccessor**（`definition` 子包）
- 角色：主键与索引值的反射读取接口及静态工厂。
- 职责：定义 `getName()`、`getValue(Object)`、`isUnique()`、`getComparator()`；`getIdAccessor(Class<?>)` 守护资源类恰有 1 个 `@ResourceId` 成员，`getIndexAccessors(Class<?>)` 守护 `@ResourceIndex` 名称唯一并实例化非接口比较器。
- 相关：由包私有 `FieldAccessor`、`MethodAccessor` 实现，供 `ResourceManager` 建索引与排序。

**ResourceAccessorProcessor**（`schema` 子包）
- 角色：Spring Bean 实例化后置处理器（继承 `InstantiationAwareBeanPostProcessorAdapter`，实现 `ApplicationContextAware`）。
- 职责：收集容器中全部 `ResourceStorage`；在 `postProcessAfterInstantiation` 扫描目标 Bean 带 `@ResourceAccessor` 的字段，字段类型为 `ResourceManager` 时按第二泛型参数注入对应管理器，否则转换注解主键字符串、创建 `ResourceMonitor` 注册到 `ResourceManager` 并立即触发一次 `update`。
- 相关：由 `ResourceXmlParser` 自动注册，协作 `ResourceStorage`、`ResourceManager`、`ResourceMonitor`。

| 类型 | 子包 | 一句话职责 |
|---|---|---|
| `ResourceConfiguration` | `annotation` | 标注资源类，配置路径 `prefix` 与 `suffix`（带 `@Inherited`） |
| `ResourceId` | `annotation` | 标注字段或方法为唯一主键，可选 `comparator` 排序器 |
| `ResourceIndex` | `annotation` | 标注字段或方法为索引，指定 `name`、`unique` 与可选 `comparator` |
| `ResourceAccessor` | `annotation` | 标注字段，声明注入管理器、单个资源实例或指定属性 |
| `FieldAccessor` / `MethodAccessor` | `definition` | `PropertyAccessor` 的包私有字段与方法反射实现 |
| `FormatDefinition` | `definition` | 封装 `FormatAdapter`、名称、路径、后缀的值对象（按 `name` 判等） |
| `ClassPathAdapter` | `path` | 经 `ClassLoader.getResourceAsStream(address + path)` 读取类路径流 |
| `HttpPathAdapter` | `path` | 经 Spring `RestTemplate.exchange` 拉取远程 HTTP 资源流 |
| `IoPathAdapter` | `path` | 委托 `StreamManager.retrieveResource` 读取流并暴露 `getVersion` |
| `ZipPathAdapter` | `path` | 从 `ZipFile` 按 `directory + path` 读取压缩包条目流 |
| `ResourceXmlHandler` / `ResourceXmlParser` | `schema` | 解析 `http://www.jstarcraft.com/core/resource` 的 `configuration`/`scan` 并注册 Bean |
| `ResourceStorageFactory` | `schema` | `FactoryBean<ResourceStorage>`，惰性调用 `ResourceStorage.instanceOf` 返回单例 |
| `StorageException` | `exception` | 模块运行时异常根类，包装装载、冲突、转换与更新错误 |

## 3. 协作关系

1. Spring 启动解析 `<resource:configuration id="..." format="..." path="...">`，`ResourceXmlHandler` 委托 `ResourceXmlParser` 注册 `ResourceAccessorProcessor` 与 `ResourceStorageFactory`；`<scan>` 下的 `<package>` 扫描含 `@ResourceConfiguration` 的类，`<class>` 加载显式类。
2. `ResourceStorageFactory.getObject()` 调用 `ResourceStorage.instanceOf(definitions, format, path)`，为每类构造 `ResourceManager`（初始化 `idAccessor`、`indexAccessors`）并执行 `load()`：`PathAdapter.getStream(address)` → `FormatAdapter.iterator(clazz, stream)` → 排序写入主键 `LinkedHashMap` 与单值/多值索引 Map。
3. 业务 Bean 实例化后，`ResourceAccessorProcessor` 注入 `ResourceManager`，或创建 `ResourceMonitor` 注册到 `ResourceManager` 并立即执行首次反射赋值；后续外部调用 `ResourceStorage.loadManager(clazz)` 时，`ResourceManager.load()` 在写锁内重建索引并 `notifyObservers()`，驱动各 `ResourceMonitor` 刷新已注入字段。

## 4. 设计决策

- 决策：路径读取（`PathAdapter`）与格式解析（`FormatAdapter`）正交解耦，且 `FormatAdapter` 的 6 种实现分拆为独立子项目共享 `com.jstarcraft.core.resource.format` 包。依据：`ResourceManager` 构造器与 7 个子项目 `pom.xml`。理由：路径与格式可独立组合，格式解析第三方库按需引入。日期：未记录（2026-12-14 扫描确认仍生效）。
- 决策：`ResourceManager.load()` 先将流完整反序列化至临时 `LinkedList`，成功后才清空并重建内存主键与索引表，同时以 `ReentrantReadWriteLock` 与 `writeLock.isHeldByCurrentThread()` 保护状态检查。依据：`ResourceManager.java` 注释“防止由于IO异常仓储彻底失效”“保证监控者可以访问”。理由：避免 IO 异常破坏已有数据，并允许写锁内观察者回调读取新数据。日期：未记录（2026-12-14 扫描确认仍生效）。
- 决策：通过 `Observable`/`Observer` 让 `ResourceMonitor` 在重载时直接反射改写业务 Bean 字段。依据：`ResourceManager.java`、`ResourceMonitor.java`。理由：代码与笔记中未说明。日期：未记录（2026-12-14 扫描确认仍生效）。
