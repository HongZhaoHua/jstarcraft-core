# jstarcraft-core-event（PROJECT.md）

> 动这个子项目之前阅读。只写长期稳定的内容：子项目的定位、结构、依赖。类的职责放各模块的 MODULE.md，未处置的问题放各模块的 ISSUES.md。

## 1. 定位

事件通道子项目。它把"触发事件 → 按事件类型投递 → 监控者处理"统一成 `EventChannel` 契约，以事件类名作为地址，支持队列（点对点）和主题（订阅发布）两种模式，并为 12 种消息后端提供通道实现。使用方面向 `EventChannel` 编程，即可在不同消息中间件之间切换。

## 2. 结构

生效代码在本子项目 `src` 下（仓库里与本 pom 同级的 `jstarcraft-core-event-*` 16 个目录是搬迁残留的旧副本，不参与 Maven 构建）：

- 根包 `com.jstarcraft.core.event`：契约与公共骨架（`EventChannel`、`EventMonitor`、`EventProducer`/`EventConsumer`、`AbstractEventChannel` 等）。
- 后端包 `amqp`、`jms`、`kafka`、`memory`、`mqtt`、`qmq`、`rabbit`、`redis`、`rocket`、`stomp`、`vertx`：每个后端一个（组）通道实现。
- `active`、`pubsub`、`websphere` 三个包只有笔记（active.txt、pubsub.txt、websphere.txt），暂无代码。

模块内各包的核心类与协作关系见 [MODULE.md](src/main/java/com/jstarcraft/core/event/MODULE.md)。

## 3. 依赖

- 项目内：compile 依赖 `jstarcraft-core-codec`（事件经其 `ContentCodec` 编解码为字节）；`AmqpEventChannel` 用到的 concurrentlinkedhashmap-lru 1.4.2 由 codec 传递依赖 common 提供。
- 外部（全部 optional，使用对应后端时由使用方自行引入；版本由仓库根 pom 的 dependencyManagement 管理）：qpid-jms-client 0.48.0、vertx-amqp-client 3.9.3、artemis-jms-client 2.15.0、kafka-clients 2.4.0、vertx-mqtt 3.9.3、qmq 1.1.25、spring-web 5.3.13、amqp-client 5.9.0、rabbitmq-jms 2.5.0、redisson 3.17.4、rocketmq-client 4.6.1、vertx-stomp 3.9.3、vertx-core 3.9.3。
- 被谁依赖：仓库内没有其他子项目依赖本子项目。

## 4. 构建与运行

- Maven 坐标：`com.jstarcraft:jstarcraft-core-event:1.0`（jar）。
- 单独构建：仓库根目录执行 `mvn -pl jstarcraft-core-event -am <目标>`。
- 测试：JUnit 4。根包的 `EventChannelTestCase` 是抽象基类（队列/主题两个用例），`EventChannelTestSuite` 聚合各后端的 `XxxEventChannelTestCase`；amqp、jms、kafka、qmq、rabbit、rocket 另有 `XxxTestCase` 起嵌入式或本地服务器（依赖 embedded-redis、qpid-broker-core、kafka-junit4、embedded-rabbitmq 等 test 依赖），部分后端测试还需要可达的外部服务。
- 对外入口：`EventChannel` 接口与各后端 `XxxEventChannel`；使用方按后端构造通道（传入客户端对象或连接参数与 `ContentCodec`），`registerMonitor` 注册监控者、`triggerEvent` 触发事件。
