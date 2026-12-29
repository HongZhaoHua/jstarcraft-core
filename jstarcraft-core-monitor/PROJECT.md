# jstarcraft-core-monitor（PROJECT.md）

> 动这个子项目之前阅读。只写长期稳定的内容：子项目的定位、结构、依赖。类的职责放各模块的 MODULE.md，未处置的问题放各模块的 ISSUES.md。

## 1. 定位

提供运行期监控的两项能力：路由（按策略在多个数据源之间切换）与追踪（获取调用栈、把业务对象按 CRON 时间片段落成 CSV/JSON 日志文件）。依赖 jstarcraft-core-common，目前没有其它子项目依赖本子项目。

## 2. 结构

- com.jstarcraft.core.monitor.route：路由。RouteStrategy 及其三种实现、balance.HashCycle 哈希环、database.RouteDataSource 路由数据源、exception.RouteException。
- com.jstarcraft.core.monitor.trace：追踪。CallTracer 及其三种实现、Log4Java1Storage 与 Log4Java2Storage 两个日志存储、StorageErrorHandler、exception.LogException。
- measure 与 throttle 包仅有笔记（measure.txt、throttle.txt），暂无代码；monitor 根包下另有 agent.txt、jmx.txt 笔记。详见 [MODULE.md](src/main/java/com/jstarcraft/core/monitor/MODULE.md)。

## 3. 依赖

- 项目内：jstarcraft-core-common（compile）；仓库内没有其它子项目依赖本子项目。
- 外部库（版本出自子项目 pom 与根 pom 的 dependencyManagement）：
  - 路由：spring-jdbc 5.3.13，RouteDataSource 继承其 AbstractDataSource。
  - 追踪：log4j 1.2.17（Log4Java1Storage）、log4j-core 2.18.0（Log4Java2Storage、StorageErrorHandler）、slf4j-api 1.7.26、transmittable-thread-local 2.11.5。
  - 度量：micrometer-core 1.5.3、metrics-core 4.1.12.1（目前仅测试代码引用 micrometer）。

## 4. 构建与运行

- Maven 坐标 com.jstarcraft:jstarcraft-core-monitor:1.0；在仓库根目录执行 mvn -pl jstarcraft-core-monitor -am <目标> 即可单独构建。
- 测试不需要外部中间件：route.database 用 Spring XML 上下文（RouteDataSourceTestCase-context.xml）装配 dbcp2 的两个 H2 数据源；trace 用测试资源 log4j.properties、log4j2.xml；measure 只用 Micrometer 的 Simple/JMX/Prometheus 注册表。
- 对外入口：route 是 RouteDataSource（普通 Spring bean，构造参数为 RouteStrategy 与 Map<String,DataSource>）；trace 的 Log4Java2Storage 注册为 Log4j2 插件（@Plugin name="Storage"，log4j2.xml 的 Configuration 以 packages="com.jstarcraft.core" 扫描），Log4Java1Storage 在 log4j 1.x properties 里按类名配置。本子项目没有 Spring 自定义命名空间。
