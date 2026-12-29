# com.jstarcraft.core.communication 契约（MODULE.md）

> 动这个模块之前阅读。只写长期稳定的内容：核心接口、核心类的职责与关系，仍然生效的设计决策。未处置的问题放同目录的 ISSUES.md。

## 1. 定位与边界

本模块（含 annotation、command、exception、message、netty、session、schema 子包）负责：把标注注解的接口方法定义为指令，在客户端与服务端之间收发请求/响应消息，并管理会话生命周期。不负责：指令的业务实现（使用方提供接口实现对象）、业务内容的编解码算法（复用 codec 子项目的 `ContentCodec`）、HTTP/WebSocket 等其他协议的传输（根包只有笔记，未实现）。所在子项目整体的结构、依赖与构建见 [PROJECT.md](../../../../../../../PROJECT.md)。

## 2. 核心接口与核心类

**CommandDispatcher**
- 角色：指令架构的调度核心，客户端与服务端各一个实例。
- 职责：持有全部 `CommandDefinition` 与按 `MessageFormat` 预建的 CSV/JSON/KRYO/STANDARD 四种 `ContentCodec`；调度线程从 `SessionReceiver` 拉会话和消息，请求交给 `CommandStrategy`，响应按序列号回填 `CommandContext`；`DelayQueue` 后台线程对未完成上下文补 `CommunicationWaitException`。
- 相关：被 `CommandManager`/`CommandProxy` 调用；与 `CommandWorker`、`SessionSender` 协作发出消息。

**CommandManager**
- 角色：使用方的编程入口。
- 职责：按会话键、多个会话键或全部会话发送指令并返回 `CommandContext`；为指令接口生成 JDK 代理（`CommandProxy`）。
- 相关：组合 `CommandDispatcher` 与 `SessionManager`。

**CommandDefinition**
- 角色：一条指令的静态定义（模块编号、指令编号、端、策略名、输入/输出定义、接口与方法）。
- 职责：`instanceOf(Method)` 从 `@CommunicationModule`/`@CommunicationCommand`/`@MessageCodec` 标注的接口方法构建；拒绝非接口方法、擦拭/通配类型与抽象、接口类型的出入参。
- 相关：持有 `InputDefinition`、`OutputDefinition`，被 `CommandDispatcher` 按"模块+指令"索引。

**CommandContext**
- 角色：一次客户端调用的上下文。
- 职责：内部持 `CompletableFuture`，`setValue`/`setException` 完成它，`getValue()` 阻塞取结果；等价性只看序列号。
- 相关：由 `CommandDispatcher.sendRequest` 创建，`receiveResponse` 或超期线程回填。

**CommandStrategy / CommandWorker**
- 角色：指令执行策略接口与单个请求的执行体。
- 职责：`CommandStrategy` 是 `execute(Runnable)` 策略接口，按名字在调度器注册，空名为默认策略；`CommandWorker` 解码参数、反射调用实现对象、把返回值编码后 `sendResponse`。策略实现由使用方提供。
- 相关：`CommandDispatcher.receiveRequest` 创建 `CommandWorker` 交给策略执行。

**CommunicationSession**
- 角色：与对端的会话上下文，内部维护收、发两个消息队列。
- 职责：`push/pullReceiveMessage` 与 `push/pullSendMessage` 让解码线程、调度线程、发送线程解耦读写；`getUpdatedAt` 记录最近活跃时间。
- 相关：`SessionManager` 管理其生命周期；Netty 实现为 `NettySession`。

**SessionManager / SessionMatcher**
- 角色：会话生命周期管理器与会话选择器；会话键为"地址:端口"字符串。
- 职责：attach/detach/getSession，按 `SessionMatcher` 过滤会话（null 匹配器返回全部）。
- 相关：`NettySessionManager` 是模块内唯一实现；`CommandManager` 经它定位会话。

**CommunicationMessage**
- 角色：线上一帧消息。
- 职责：帧结构 `[0xFFFFFFFF][length][CRC32][head][body][tail]`，`readFrom`/`writeTo` 负责整帧读写与校验；head 为 [sequence][instant][command][module]，body 为 [格式字节][内容]（格式带 zip 掩码），tail 为 [check][content]。
- 相关：body 内容由 `InputDefinition`/`OutputDefinition` 生成，帧编解码由 Netty 编码器/解码器完成。

其余类（类名 — 职责）：

| 类 | 职责 |
| --- | --- |
| CommunicationModule / CommunicationCommand / CommandVariable / MessageCodec | 指令契约注解：模块端与编号、指令编号/策略/出入参类型、参数映射到消息头/体/尾/会话的方式、输入输出格式与 zip |
| InputDefinition / OutputDefinition / VariableDefinition | 方法出入参与消息体双向转换：`getMessageBody` 编码，`getInputValues`/`getOutputValue` 解码 |
| CommandProxy | `InvocationHandler`：接口方法调用转 `sendRequest` 并阻塞 `CommandContext.getValue()` |
| NettyConnector / NettyClientConnector / NettyServerConnector | 连接器接口：start/stop/checkData/getState；客户端另有 open/close 地址 |
| NettySession / NettySessionManager | `CommunicationSession`/`SessionManager` 的 Netty 实现，context 为 `Channel`（TCP）或 `InetSocketAddress`（UDP） |
| NettyTcpClientConnector / NettyTcpServerConnector | TCP 连接器：`Bootstrap`/`ServerBootstrap` 建连，清理者与发送者后台线程，同时充当 `SessionReceiver`/`SessionSender` |
| NettyTcpMessageEncoder / NettyTcpMessageDecoder | TCP 帧编解码；解码器按 `MESSAGE_MARK` 定位帧起点并丢弃非法字节 |
| NettyUdpClientConnector / NettyUdpServerConnector | UDP 连接器：一个 `DatagramPacket` 一帧，连接器内直接编解码，会话按对端地址建立 |
| NettyBufferInputStream / NettyBufferOutputStream | `ByteBuf` 与 `InputStream`/`OutputStream` 的适配 |
| CommunicationDispatcherFactory / CommunicationXmlHandler / CommunicationXmlParser | Spring `FactoryBean` 与自定义命名空间装配：扫描 `@CommunicationModule` 接口生成定义，随容器刷新启动、关闭停止 `CommandDispatcher` |
| exception 包：CommunicationException 及 Configuration/Definition/Message/Session/State/Wait 六个细分异常 | 异常根 `CommunicationException extends RuntimeException`，细分异常继承它 |

## 3. 协作关系

1. 装配期：`CommunicationXmlParser` 扫描 `@CommunicationModule` 接口生成 `CommandDefinition` 集合，`CommunicationDispatcherFactory` 创建 `CommandDispatcher`，并在 `ContextRefreshedEvent` 时把容器中匹配的实现对象绑定给定义、启动调度线程；连接器由同一 Spring 上下文配置并 start。
2. 发送：调用代理方法（或 `CommandManager.executeCommand`）→ `InputDefinition.getMessageBody` 编码 → `CommandDispatcher.sendRequest` 生成序列号，客户端登记 `CommandContext` 并投递超期延时任务 → `session.pushSendMessage` → `sender.pushSession`。
3. 传输：连接器发送线程 `pullSendMessage` 取消息，经 `NettyTcpMessageEncoder`（UDP 在连接器内 `CommunicationMessage.writeTo`）写出；对端解码器读出整帧，`checkData` 推入会话接收队列并把会话压入 `SessionReceiver` 队列。
4. 执行：服务端 `CommandDispatcher` 调度线程拉取消息 → `receiveRequest` → `CommandStrategy.execute(CommandWorker)` → `InputDefinition.getInputValues` 解码 → 反射调用实现对象 → `OutputDefinition.getMessageBody` 编码响应 → `sendResponse` 回传。
5. 回包：客户端 `receiveResponse` 按序列号取出 `CommandContext`，`OutputDefinition.getOutputValue` 解码后 `setValue`；调用方经 `getValue()` 取到结果，超期则得到 `CommunicationWaitException`。

## 4. 设计决策

- 会话生命周期与连接解耦：`NettySession` 以"地址:端口"为键由 `NettySessionManager` 持有，`Channel` 或对端地址只是会话的 context；连接断开将会话放入延时队列等待重连，超期才 detach（依据：command.txt"SocketSession的生命周期与Channel没有关系"、`NettyTcpClientConnector` 清理者线程；日期：未记录，2026-12-14 扫描确认仍生效）。
- 指令以"接口 + 编号"定位：消息头只携带模块编号（byte[]）与指令编号（byte），`name` 属性仅作展示（依据：`CommunicationModule.code()`、`CommunicationCommand.code()` 与 `MessageHead` 结构；理由：代码与笔记中未说明）。
- 统一消息帧带标志字与 CRC32 校验：`CommunicationMessage.readFrom` 校验 `0xFFFFFFFF` 标志与 CRC32，不匹配抛 `CommunicationException`（依据：`CommunicationMessage` 常量与 Javadoc）。
- 编解码器随调度器预建：构造时以全部指令的出入参类型建立共享 `CodecDefinition`，为四种消息格式各建一个 `ContentCodec`（依据：`CommandDispatcher` 构造器）。
- 客户端等待基于序列号加 `CompletableFuture`，超期由延时队列后台线程补 `CommunicationWaitException`（依据：`CommandContext`、`CommandDispatcher.expireTask`）。
