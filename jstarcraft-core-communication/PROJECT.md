# jstarcraft-core-communication（PROJECT.md）

> 动这个子项目之前阅读。只写长期稳定的内容：子项目的定位、结构、依赖。类的职责放各模块的 MODULE.md，未处置的问题放各模块的 ISSUES.md。

## 1. 定位

基于 Netty 的远程指令通讯子项目。使用方在接口方法上标注 `@CommunicationModule`、`@CommunicationCommand`、`@CommandVariable`，本子项目把接口方法转换为跨网络的请求/响应指令，提供统一的二进制消息帧、会话管理和执行策略调度。在 JStarCraft Core 中承担客户端与服务端之间的远程调用通道。

## 2. 结构

生效代码在本子项目 `src` 下，主代码包：

- `annotation`：指令契约注解（模块、指令、变量、输入输出编解码格式）。
- `command`：指令定义与调度核心（`CommandDispatcher`、`CommandManager`、出入参定义）。
- `message`：线上一帧 `CommunicationMessage` 的结构（head/body/tail 与消息格式）。
- `netty`（含 `netty.tcp`、`netty.udp`）：基于 Netty 的连接器、会话实现与帧编解码。
- `session`：会话抽象（`CommunicationSession`、`SessionManager`、收发会话接口）。
- `schema`：Spring XML 自定义命名空间装配。
- `exception`：异常根类 `CommunicationException` 及细分异常。

模块内各包的核心类与协作关系见 [MODULE.md](src/main/java/com/jstarcraft/core/communication/MODULE.md)。

根包本身没有 Java 文件，只有设计笔记（communication.txt、feign.txt、graphql.txt、http.txt、servlet.txt、websocket.txt）：HTTP、WebSocket、Servlet、Feign、GraphQL 尚无代码，当前传输只实现了 Netty 的 TCP 和 UDP。

## 3. 依赖

- 项目内：compile 依赖 `jstarcraft-core-codec`（消息体经其 `ContentCodec` 编解码）。
- 外部：netty-all 4.1.44.Final（版本由仓库根 pom 的 dependencyManagement 管理）；fastutil 8.2.2、commons-lang3、slf4j-api、concurrentlinkedhashmap-lru 1.4.2 等由 `jstarcraft-core-codec` 传递依赖 `jstarcraft-core-common` 提供。
- 被谁依赖：仓库内没有其他子项目依赖本子项目。

## 4. 构建与运行

- Maven 坐标：`com.jstarcraft:jstarcraft-core-communication:1.0`（jar）。
- 单独构建：仓库根目录执行 `mvn -pl jstarcraft-core-communication -am <目标>`。
- 测试：JUnit 4，command、message、netty、session 四个套件；netty 测试经 `@RunWith(SpringJUnit4ClassRunner.class)` 加载 `src/test/resources/com/jstarcraft/core/communication/netty/tcp/NettyTcpTestCase-context.xml`、`netty/udp/NettyUdpTestCase-context.xml`，在测试进程内同时启动客户端与服务端连接器，不需要外部中间件。
- 对外入口：Spring XML 命名空间 `http://www.jstarcraft.com/core/communication`（`META-INF/spring.handlers` 注册 `CommunicationXmlHandler`，XSD 为 `src/main/resources/com/jstarcraft/core/communication/schema/communication.xsd`）；编程入口是 `CommandManager`（发送指令、获取接口代理）与 `NettyTcpClientConnector`/`NettyTcpServerConnector`/`NettyUdpClientConnector`/`NettyUdpServerConnector` 连接器。
