# com.jstarcraft.core.monitor 契约（MODULE.md）

> 动这个模块之前阅读。只写长期稳定的内容：核心接口、核心类的职责与关系，仍然生效的设计决策。未处置的问题放同目录的 ISSUES.md。

## 1. 定位与边界

- route 负责按策略选择数据源：RouteStrategy 决定选哪个键，RouteDataSource 把键映射到 javax.sql.DataSource 并转发连接调用；balance.HashCycle 提供一致性哈希选键。
- trace 负责两件事：获取当前调用栈（CallTracer 与三种实现）；把业务对象按 CRON 时间片段写成分文件的 CSV/JSON 日志（Log4Java1Storage、Log4Java2Storage）。
- 不负责：日志门面与日志框架自身的配置管理；度量与节流（measure、throttle 包仅有笔记，暂无代码）；字节码增强（agent 笔记）。

## 2. 核心接口与核心类

### route

**RouteStrategy**
- 角色：路由策略接口。
- 职责：chooseDataSource(List<String> keys) 从候选键中返回一个键。
- 相关：NestRouteStrategy、RandomRouteStrategy、RollRouteStrategy 三个实现；RouteDataSource 持有它。

**NestRouteStrategy**
- 角色：嵌套路由策略，配合切面或手动压栈使用。
- 职责：以 ThreadLocal<LinkedList<String>> 维护每线程键栈；pushKey/pullKey 手动进出栈，scopeKey 返回 AutoCloseable 支持 try-with-resources；chooseDataSource 忽略入参、返回栈顶键。
- 相关：RouteDataSourceTestCase 用 pushKey/pullKey 驱动数据源切换。

RandomRouteStrategy 用 common 的 RandomUtility 随机返回一个键；RollRouteStrategy 用 AtomicInteger 计数轮询（Math.abs(count.getAndIncrement()) % keys.size()）。

**HashCycle**
- 角色：一致性哈希环（balance.txt 笔记称一致性 Hash，与代码相符）。
- 职责：用 StringHashFunction 把节点键映射为整数哈希，TreeMap 维护哈希到节点的映射；createNode/deleteNode 维护环，键重复或哈希冲突、节点不存在时抛 RouteException；selectNode 沿环顺时针取第一个哈希不小于键哈希的节点，越过尾部回绕到首节点；每个键只占环上一个点，无虚拟节点；全部方法 synchronized。
- 相关：构造参数是 common 的 StringHashFunction（如 HashUtility::additiveStringHash32）。

**RouteDataSource**
- 角色：路由数据源，继承 Spring JDBC 的 AbstractDataSource（实现 javax.sql.DataSource）。
- 职责：持有 RouteStrategy 与 Map<String,DataSource>；getConnection 经 switchDataSource() 用策略选键并转发到对应数据源；attachDataSource/detachDataSource/setStrategy 在写锁下动态调整，选键在读锁下进行；unwrap/isWrapperFor 透传给当前数据源。
- 相关：构造参数为 RouteStrategy 与 Map<String,DataSource>；包异常根类是 RouteException。

### trace

**CallTracer**
- 角色：调用栈追踪接口。
- 职责：getCallLevels() 返回调用层数；getCallClass(int)/getCallMethod(int) 按层取类名/方法名，level 0 是构造点所在调用（被叫者），level 1 是其调用方（呼叫者）；getCalleeClass/Method 与 getCallerClass/Method 是 default 方法。
- 相关：SecurityManagerTracer、ThreadStackTracer、ThrowableStackTracer 三个实现；抽象用例 CallTracerTestCase 验证 caller/callee 约定。

三种实现的调用栈都在构造时快照：SecurityManagerTracer 继承 java.lang.SecurityManager，用 getClassContext() 取类栈，getCallMethod 抛 UnsupportedOperationException；ThreadStackTracer 用 Thread.currentThread().getStackTrace()；ThrowableStackTracer 用 new Throwable().getStackTrace()。各实现都有 DEFAULT_OFFSET 常量，并可用 offset 构造参数调整层级起点。

**Log4Java1Storage**
- 角色：Log4j 1.x 自定义 FileAppender，按对象落盘。
- 职责：由 properties 配置 cron、format（CSV/JSON）、names、path、zone；doAppend 约定消息为 Object[]：[0] 是 Instant，[1] 是被记录对象，其余是路径变量；对象经 common 的 CsvUtility/JsonUtility 序列化，路径经 StringSubstitutor 展开（{$yyyy} 取 CRON 上一个时间点再按其后的格式格式化，其余按 names 变量替换），FileAppender 按路径缓存；反射改写 LoggingEvent.renderedMessage 为序列化结果；activateOptions 置空以阻止默认行为。
- 相关：依赖 common 的 CsvUtility、JsonUtility、CronExpression；失败抛 LogException。

**Log4Java2Storage**
- 角色：Log4j2 自定义 Appender，@Plugin(name="Storage")，经 Builder 构建、在 log4j2.xml 以 Storage 元素配置。
- 职责：与 Log4Java1Storage 相同的 [Instant, 对象, 变量...] 参数约定与 CSV/JSON 序列化，直接写 FileOutputStream；cache 记录每个路径最近写入时间，常驻清理线程按 period 秒关闭过期流；JVM 关闭钩子统一关流；构造时 setHandler(new StorageErrorHandler())。
- 相关：StorageErrorHandler 把 Appender 错误写入 Log4j2 StatusLogger；LogException 继承 log4j2 的 LoggingException。

## 3. 协作关系

route 的一次典型取连接过程（见 RouteDataSourceTestCase）：

1. 业务代码 strategy.pushKey("leftDataSource") 压入路由键。
2. dataSource.getConnection() 触发 switchDataSource()：在读锁下调 strategy.chooseDataSource(keys) 得到键，从 Map 取出对应 DataSource，返回其连接。
3. strategy.pullKey() 恢复键栈。

trace 的一次典型落盘过程（见 Log4Java1StorageTestCase 与测试资源 log4j2.xml）：

1. 使用方在日志配置里声明 Storage（Log4j1 按类名配置 Appender，Log4j2 用 Storage 插件元素），给出 cron/format/names/path/zone(/period)。
2. 使用方调用 logger.info(new Object[]{instant, 对象, 变量...})。
3. Storage 把对象序列化为 CSV/JSON，用 CRON 上一个时间点与变量展开文件路径写入，实现按时间片段与变量分文件。

## 4. 设计决策

- 路由的键选择与数据源管理分离：RouteStrategy 只负责选键，RouteDataSource 负责键到数据源的映射、并发控制与连接转发；依据：RouteStrategy 接口与 RouteDataSource 的结构。日期：未记录（2026-12-14 扫描确认仍生效）。
- 落盘复用日志体系而非自建写入通道：分别扩展 Log4j 1.x FileAppender 与 Log4j2 AbstractAppender，并约定消息前两个参数为 Instant 与被记录对象；依据：两个 Storage 的 doAppend/append 与测试资源 log4j.properties、log4j2.xml。日期：未记录（2026-12-14 扫描确认仍生效）。
- 日志文件路径由 CRON 时间片段与命名变量共同决定，经 StringSubstitutor 展开后按路径缓存写入流；依据：两个 Storage 的 getPath 与缓存字段。日期：未记录（2026-12-14 扫描确认仍生效）。
- 对象序列化格式由 format 配置决定为 CSV 或 JSON，转换复用 common 的 CsvUtility/JsonUtility；依据：两个 Storage 的 Format 枚举与 import。日期：未记录（2026-12-14 扫描确认仍生效）。
