# jstarcraft-core-cache（PROJECT.md）

> 动这个子项目之前阅读。只写长期稳定的内容：子项目的定位、结构、依赖。类的职责放各模块的 MODULE.md，未处置的问题放各模块的 ISSUES.md。

## 1. 定位

实现 Cache-As-SoR 模式的内存与持久化一体化缓存子项目，位于 `jstarcraft-core-storage-api` 之上，统一管理缓存对象的内存淘汰、变更拦截与同步/异步持久化。

## 2. 结构

顶层包 `com.jstarcraft.core.cache`（契约见 [MODULE.md](src/main/java/com/jstarcraft/core/cache/MODULE.md)），包含 7 个子包：

- `com.jstarcraft.core.cache`：核心入口 `CacheService`、元数据 `CacheInformation`、索引 `CacheIndex`、实体缓存 `EntityCacheManager` 与区域缓存 `RegionCacheManager`。
- `com.jstarcraft.core.cache.annotation`：缓存配置 `@CacheConfiguration`、变更触发 `@CacheChange` 与自动装配 `@CacheAccessor` 注解。
- `com.jstarcraft.core.cache.transience`：内存策略（定时分段 `Delayed`、LRU `LeastRecentlyUsed`、自定义 `UserDefined`）与弱引用容器 `WeakElementManager`。
- `com.jstarcraft.core.cache.persistence`：持久化策略（立即 `Prompt`、队列 `Queue`、定时 CRON `Schedule`）与写操作合并单元 `PersistenceElement`。
- `com.jstarcraft.core.cache.proxy`：基于 Javassist 的字节码代理转换器（`JavassistEntityProxy`、`JavassistRegionProxy`）。
- `com.jstarcraft.core.cache.schema`：Spring XML 自定义命名空间解析、`CacheServiceFactory` 与 `@CacheAccessor` 字段注入处理器。
- `com.jstarcraft.core.cache.exception`：以 `CacheException` 为根的 6 个运行时异常类。

## 3. 依赖

- 项目内 compile 依赖：`jstarcraft-core-storage-api`（传递引入 `jstarcraft-core-codec`、`jstarcraft-core-common` 及 Spring Context、ConcurrentLinkedHashMap 等）。
- 外部 compile 依赖：`org.javassist:javassist` 3.24.1-GA。
- test 依赖：`jstarcraft-core-storage-berkeley`、`-hibernate`、`-mongo`、`-mybatis`，以及 `junit` 4.13.1、`spring-test` 5.3.13、`commons-dbcp2` 2.6.0、`h2` 2.1.214、`mysql-connector-java` 8.0.30、`de.flapdoodle.embed.mongo` 3.4.8、`curator-test` 4.2.0 与 Log4j2 桥接器。
- 被谁依赖：仓库内无其他子项目依赖本子项目。

## 4. 构建与运行

- Maven 坐标：`com.jstarcraft:jstarcraft-core-cache:1.0`（jar）。
- 单独构建：仓库根目录执行 `mvn -pl jstarcraft-core-cache -am test-compile`（JDK 1.8，UTF-8）。
- 运行测试：`CacheTestSuite` 覆盖注解、四种存储后端 CRUD、内存与持久策略，使用内嵌 H2、内嵌 MongoDB（Flapdoodle）及本地目录 Berkeley DB，无需外部独立服务；另有独立套件 `ProxyTestSuite`。
- 对外入口：通过 Spring XML 命名空间 `http://www.jstarcraft.com/core/cache` 的 `<cache:configuration>` 装配 `CacheService`（或直接实例化并调用 `start()`/`stop()`），使用方通过 `@CacheAccessor` 注入 `EntityManager` 或 `RegionManager`。
