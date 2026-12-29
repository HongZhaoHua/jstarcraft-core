# com.jstarcraft.core.resource.format 契约（MODULE.md）

> 动这个模块之前阅读。只写长期稳定的内容：核心接口、核心类的职责与关系，仍然生效的设计决策。未处置的问题放同目录的 ISSUES.md。

## 1. 定位与边界

归属子项目：[jstarcraft-core-resource-property](../../../../../../../../PROJECT.md)。本模块贡献 `com.jstarcraft.core.resource.format` 包的 Properties 实现（该包拆分在 7 个 resource jar 中），负责将点分键路径的 `.properties` 流解析并聚合为多个资源对象；不负责路径读取与索引存储。

## 2. 核心接口与核心类

**PropertyFormatAdapter**
- 角色：`FormatAdapter` 的 Properties 实现类（直接实现接口）。
- 职责：经 `java.util.Properties.load` 读取键值对并放入 `TreeMap` 排序；按 `.` 拆分键名，以首段作为 `@ResourceId` 字段值分组实例化对象，其余各段通过正则 `([^\[]+)(?:\[(.+)\])?$` 递归填充普通属性（含泛型 `TypeVariable` 解析）、嵌套对象、数组（`field[i]`）、`Map`（`field[k]`）与 `List`（`field[i]`），叶值交由 `ConversionUtility.convert` 转换；异常包装为 `StorageException`。
- 相关：实现 `resource-api` 的 `FormatAdapter`，依赖 `@ResourceId`、`ConversionUtility`、`ReflectionUtility`、`TypeUtility`。

## 3. 协作关系

`ResourceManager.load()` 调用 `PropertyFormatAdapter.iterator(clazz, stream)`，先定位资源类唯一的 `@ResourceId` 字段，再按排序后的键依次创建或复用对应主键的实例并递归调用 `process(...)` 反射构建嵌套成员，最终返回 `HashMap.values().iterator()`。要求资源类的 `@ResourceId` 标注在字段上，嵌套对象、集合及映射字段为可无参反射构造的具体类型。

## 4. 设计决策

- 决策：约定 `<主键>.<属性路径>=<值>` 语法在单个 `.properties` 文件中表达多条记录，并将键导入 `TreeMap` 排序后按顺序展开下标。依据：`PropertyFormatAdapter.java` 与测试数据 `PropertyPerson.properties`。理由：代码与笔记中未说明。日期：未记录（2026-12-14 扫描确认仍生效）。
