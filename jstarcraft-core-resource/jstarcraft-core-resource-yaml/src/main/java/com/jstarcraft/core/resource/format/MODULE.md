# com.jstarcraft.core.resource.format 契约（MODULE.md）

> 动这个模块之前阅读。只写长期稳定的内容：核心接口、核心类的职责与关系，仍然生效的设计决策。未处置的问题放同目录的 ISSUES.md。

## 1. 定位与边界

归属子项目：[jstarcraft-core-resource-yaml](../../../../../../../../PROJECT.md)。本模块贡献 `com.jstarcraft.core.resource.format` 包的 YAML 实现（该包拆分在 7 个 resource jar 中），负责将顶层为序列的 YAML 输入流反序列化为资源对象迭代器；不负责路径读取与索引存储。

## 2. 核心接口与核心类

**YamlFormatAdapter**
- 角色：`FormatAdapter` 的 YAML 实现类（直接实现接口）。
- 职责：持有静态 `YAMLMapper`（配置 `PropertyAccessor.FIELD` 为 `Visibility.ANY` 并注册 `JavaTimeModule`）；在 `iterator(Class<E>, InputStream)` 中通过 `TypeUtility.parameterize(LinkedList.class, clazz)` 与 `JsonUtility.type2Java` 构造目标 `JavaType`，调用 `TYPE_CONVERTER.readValue(stream, type)` 返回 `LinkedList<E>` 迭代器，异常包装为 `StorageException`。
- 相关：实现 `resource-api` 的 `FormatAdapter`，委托 Jackson `YAMLMapper` 与 `JsonUtility`、`TypeUtility`（实现结构与 `JsonFormatAdapter` 对称，未共享基类）。

## 3. 协作关系

`ResourceManager.load()` 调用 `YamlFormatAdapter.iterator(clazz, stream)`，由静态 `YAMLMapper` 将 YAML 序列流整体反序列化为 `LinkedList<E>` 并返回迭代器。资源类需提供无参构造器，无需公开 setter。

## 4. 设计决策

- 决策：使用独立静态 `YAMLMapper`，将字段可见性设为 `Visibility.ANY` 并注册 `JavaTimeModule`。依据：`YamlFormatAdapter.java` 静态代码块。理由：支持直接向私有字段反序列化及 `java.time` 日期时间类型。日期：未记录（2026-12-14 扫描确认仍生效）。
