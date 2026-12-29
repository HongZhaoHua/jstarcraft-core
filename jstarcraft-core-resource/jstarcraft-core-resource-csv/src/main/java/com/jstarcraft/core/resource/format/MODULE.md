# com.jstarcraft.core.resource.format 契约（MODULE.md）

> 动这个模块之前阅读。只写长期稳定的内容：核心接口、核心类的职责与关系，仍然生效的设计决策。未处置的问题放同目录的 ISSUES.md。

## 1. 定位与边界

归属子项目：[jstarcraft-core-resource-csv](../../../../../../../../PROJECT.md)。本模块贡献 `com.jstarcraft.core.resource.format` 包的 CSV 解析实现（该包拆分在 7 个 resource jar 中），负责将 CSV 输入流反序列化为资源对象迭代器；不负责路径获取、索引构建与 Bean 注入。

## 2. 核心接口与核心类

**CsvFormatAdapter**
- 角色：`FormatAdapter` 的 CSV 实现类（直接实现接口）。
- 职责：通过构造参数配置列分隔符 `delimiter`（默认 `,`）与表头行数 `metaNumber`（默认 `1`）；在 `iterator(Class<E>, InputStream)` 中以 `EasyExcel.read(..., ExcelTypeEnum.CSV)` 配合内部 `CsvFormatListener` 读取全部数据行，将解析与转换异常包装为 `StorageException`。
- 相关：实现 `resource-api` 的 `FormatAdapter`；复杂列配合子包 `format.csv.CsvJsonConverter`。

**CsvJsonConverter**（子包 `com.jstarcraft.core.resource.format.csv`）
- 角色：EasyExcel `Converter<Object>` 实现类。
- 职责：在 `@ExcelProperty(converter = CsvJsonConverter.class)` 标注的字段上，借助 `JsonUtility.string2Object`（按字段泛型类型）与 `JsonUtility.object2String` 完成单元格 JSON 文本与 Java 对象的双向转换。
- 相关：被 EasyExcel 读取/写入流程调用。

## 3. 协作关系

`ResourceManager.load()` 调用 `CsvFormatAdapter.iterator(clazz, stream)`，构造 `EasyExcel` CSV 读取器并通过 `CsvReadWorkbookHolder` 应用分隔符，执行 `reader.readAll()` 将各行对象收集至 `CsvFormatListener`（复杂列触发 `CsvJsonConverter`），最终返回结果列表的 `Iterator<E>`。资源类需使用 `@ExcelProperty` 映射表头并提供 setter。

## 4. 设计决策

- 决策：复用 `EasyExcel` 的 `ExcelTypeEnum.CSV` 读取机制解析 CSV 文件。依据：`CsvFormatAdapter.java` 与 `pom.xml`。理由：代码与笔记中未说明。日期：未记录（2026-12-14 扫描确认仍生效）。
