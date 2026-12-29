# com.jstarcraft.core.event 契约（MODULE.md）

> 动这个模块之前阅读。只写长期稳定的内容：核心接口、核心类的职责与关系，仍然生效的设计决策。未处置的问题放同目录的 ISSUES.md。

## 1. 定位与边界

本模块负责：定义事件通道契约（`EventChannel`）与两种投递模式（`EventMode.QUEUE` 点对点、`EventMode.TOPIC` 订阅发布），以事件类名作为投递地址，管理监控者的注册注销，并为各消息后端提供统一的公共骨架。不负责：事件本身的业务语义、各后端客户端的连接建立（构造通道时由使用方传入客户端对象或连接参数）、消息内容的编解码算法（调用 codec 子项目的 `ContentCodec`）。所在子项目整体的结构、依赖与构建见 [PROJECT.md](../../../../../../../PROJECT.md)。

## 2. 核心接口与核心类

**EventChannel**
- 角色：事件通道契约，模块对外的统一抽象。
- 职责：`getMode`/`getName`、start/stop 生命周期；`registerMonitor`/`unregisterMonitor`/`getMonitors` 管理某事件类的监控者；`triggerEvent` 触发事件。Javadoc 明确"使用类名作为地址"。
- 相关：所有后端通道的父接口；与 `EventManager`、`EventMonitor` 协作。

**AbstractEventChannel**
- 角色：各后端通道的公共骨架。
- 职责：维护 `ConcurrentMap<Class, EventManager>`（事件类 → 监控者集合）与 `getMode`/`getName`/注册注销的通用实现；持有 `Supplier<String> getter`/`Consumer<String> setter`，把随消息携带的"JStarCraftContext"属性读入与写出。
- 相关：`triggerEvent` 的投递逻辑由每个后端自行实现。

**EventMonitor**
- 角色：事件监控者（消费方）契约。
- 职责：`onEvent(T event)` 处理一个事件； QUEUE 模式下同一事件的多个监控者随机命中一个，TOPIC 模式下全部命中。
- 相关：由使用方实现并注册到通道。

**EventProducer / EventConsumer 与 AbstractEventProducer / AbstractEventConsumer**
- 角色：通道内部生产端与消费端的抽象，与 `EventChannel` 平行的两个细粒度契约。
- 职责：各自持有名称与生命周期；`EventProducer.triggerEvent` 发事件，`EventConsumer` 管理监控者注册。抽象实现提供公共字段。模块内只有 rocket 后端使用（`RocketEventProducer`/`RocketEventConsumer`），其余后端直接实现 `EventChannel`。
- 相关：Rocket 后端把生产与消费拆到这两个类，`RocketEventChannel` 组合它们。

**EventManager**
- 角色：一个事件类的监控者集合。
- 职责：attach/detach 监控者并同步重建快照数组，`iterator()` 基于快照遍历，遍历期间注册注销不影响迭代。
- 相关：被 `AbstractEventChannel` 按 `ConcurrentMap<Class, EventManager>` 管理，投递时随机取（`getMonitor(int)`）或遍历全部。

各后端通道（模式为构造时固定还是参数可指定）：

| 通道 | 模式 | 客户端库 |
| --- | --- | --- |
| MemoryQueueEventChannel / MemoryTopicEventChannel | 固定 QUEUE / 固定 TOPIC | 无（JDK 内存队列/线程池） |
| KafkaEventChannel | QUEUE/TOPIC 参数 | kafka-clients（KafkaProducer/KafkaConsumer） |
| RedisQueueEventChannel / RedisTopicEventChannel | 固定 QUEUE / 固定 TOPIC | redisson（RBlockingQueue/RTopic，父类 RedisEventChannel） |
| RocketEventChannel（+ RocketEventProducer、RocketEventConsumer） | QUEUE/TOPIC 参数 | rocketmq-client（DefaultMQProducer/DefaultMQPushConsumer） |
| RabbitEventChannel | QUEUE/TOPIC 参数 | amqp-client（com.rabbitmq.client.Channel） |
| AmqpEventChannel | QUEUE/TOPIC 参数 | qpid-jms-client（javax.jms.Session） |
| JmsEventChannel | QUEUE/TOPIC 参数 | 任意 JMS `ConnectionFactory`（如 artemis-jms-client） |
| MqttTopicEventChannel | 固定 TOPIC | vertx-mqtt（MqttClient） |
| StompEventChannel | QUEUE/TOPIC 参数 | vertx-stomp（StompClientConnection） |
| VertxEventChannel | QUEUE/TOPIC 参数 | vertx-core（EventBus，QUEUE 用 send、TOPIC 用 publish） |
| QmqEventChannel | QUEUE/TOPIC 参数 | qmq（qunar.tc.qmq 的 producer/consumer provider）与 spring-web（RestTemplate 调管理接口） |

## 3. 协作关系

1. 启动：使用方构造后端通道（传入客户端对象/连接参数、名称与 `ContentCodec`）并 `start()`；`registerMonitor(Set<Class>, EventMonitor)` 以事件类为键建立 `EventManager`，多数后端此时才创建该事件类的消费者并启动拉取线程。
2. 发布：`triggerEvent(event)` 以 `事件类名` 为地址（如 Kafka 的主题为 `通道名.类名`、Vert.x 的 EventBus 地址为 `通道名.类名`、RocketMQ 的 tag 为类名），用 `ContentCodec` 把事件编码为字节后交给后端客户端发出；`getter` 提供的上下文串随消息头属性（"JStarCraftContext"）一起发出。
3. 消费：后端拉取线程收到字节后 `codec.decode(事件类, bytes)` 还原事件，把头属性经 `setter` 交还使用方；QUEUE 模式从 `EventManager` 随机取一个 `EventMonitor` 调 `onEvent`，TOPIC 模式遍历调用全部监控者，单个监控者的异常记录日志不中断投递。
4. 注销：`unregisterMonitor` 移除监控者，该事件类再无监控者时关闭并移除对应的后端消费者与拉取线程；`stop()` 结束通道。

## 4. 设计决策

- 事件以类名作为地址：通道按事件类型寻址，一个事件类对应一个后端主题/队列/地址，监控者按类注册（依据：`EventChannel` Javadoc"使用类名作为地址"与各通道 `name + 类名` 的拼法；日期：未记录，2026-12-14 扫描确认仍生效）。
- 同一套契约覆盖队列与主题两种模式，后端差异封装在 `XxxEventChannel`：监控者的分发规则（随机一个/全部）与地址规则在根包统一，连接细节留在各后端包（依据：`EventMode`、根包公共骨架与各后端实现的结构）。
- 队列/主题双模式通道由构造参数决定模式，模式固定的通道在构造器中写死（依据：`KafkaEventChannel(EventMode, ...)`、`MemoryQueueEventChannel` 固定 `EventMode.QUEUE` 等）。
- 事件内容统一经 `ContentCodec` 编码为字节传输，编码器由使用方选择（依据：各通道构造器的 `ContentCodec codec` 参数与 `triggerEvent` 中的 `codec.encode`）。
