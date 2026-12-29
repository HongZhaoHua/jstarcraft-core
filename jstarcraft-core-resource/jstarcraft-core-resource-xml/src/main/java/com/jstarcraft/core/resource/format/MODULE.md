# com.jstarcraft.core.resource.format 契约（MODULE.md）

> 动这个模块之前阅读。只写长期稳定的内容：核心接口、核心类的职责与关系，仍然生效的设计决策。未处置的问题放同目录的 ISSUES.md。

## 1. 定位与边界

归属子项目：[jstarcraft-core-resource-xml](../../../../../../../../PROJECT.md)。本模块贡献 `com.jstarcraft.core.resource.format` 包的 XML 实现（该包拆分在 7 个 resource jar 中），负责以 JAXB 解包包含多条资源元素的 XML 输入流；不负责路径读取与索引存储。

## 2. 核心接口与核心类

**XmlFormatAdapter**
- 角色：`FormatAdapter` 的 XML 实现类（直接实现接口）。
- 职责：在 `iterator(Class<E>, InputStream)` 中创建包含 `XmlUtility.Wrapper.class` 与 `clazz` 的 `JAXBContext`，通过 `Unmarshaller.unmarshal(new StreamSource(stream), Wrapper.class)` 反序列化出 `Wrapper<E>` 并返回 `wrapper.getInstances().iterator()`，异常包装为 `StorageException`。
- 相关：实现 `resource-api` 的 `FormatAdapter`，委托 JAXB 与 `jstarcraft-core-common` 的 `XmlUtility.Wrapper`。

## 3. 协作关系

`ResourceManager.load()` 调用 `XmlFormatAdapter.iterator(clazz, stream)`，由 JAXB 按 `XmlUtility.Wrapper` 的 `@XmlAnyElement(lax = true)` 将根标签下的各子元素解包为 `List<E>` 并返回迭代器。资源类需标注 JAXB 注解（如 `@XmlRootElement`、`@XmlAccessorType`、`@XmlAttribute`）。

## 4. 设计决策

- 决策：通过 `JAXBContext` 配合 `XmlUtility.Wrapper` 解包 XML 集合，未采用 Jackson `XmlMapper`。依据：`XmlFormatAdapter.java` 与 `XmlUtility.java`。理由：代码与笔记中未说明。日期：未记录（2026-12-14 扫描确认仍生效）。
