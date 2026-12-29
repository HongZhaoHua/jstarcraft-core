# com.jstarcraft.core.resource.format 契约（MODULE.md）

> 动这个模块之前阅读。只写长期稳定的内容：核心接口、核心类的职责与关系，仍然生效的设计决策。未处置的问题放同目录的 ISSUES.md。

## 1. 定位与边界

归属子项目：[jstarcraft-core-resource-excel](../../../../../../../../PROJECT.md)。本模块贡献 `com.jstarcraft.core.resource.format` 包的 Excel 实现（该包拆分在 7 个 resource jar 中），提供基于 EasyExcel 的 `XlsFormatAdapter` 与基于 Apache POI SAX 的 `XlsxFormatAdapter`；不负责路径读取与索引存储。

## 2. 核心接口与核心类

**XlsFormatAdapter**
- 角色：`FormatAdapter` 的 EasyExcel 实现类（直接实现接口）。
- 职责：接收 `metaNumber` 表头行数（默认 `1`）；在 `iterator(Class<E>, InputStream)` 中经 `EasyExcel.read` 开启 `COMMENT`/`HYPERLINK`/`MERGE` 额外信息读取，通过内部 `ExcelFormatListener` 收集全部 Sheet 的数据对象，转换与读取异常包装为 `StorageException`。资源类以 `@ExcelProperty` 映射列并提供 setter。
- 相关：实现 `FormatAdapter`；复杂列配合子包 `format.excel.ExcelJsonConverter`。

**XlsxFormatAdapter**
- 角色：`FormatAdapter` 的 POI SAX 实现类（直接实现接口），用于 `.xlsx`。
- 职责：打开 `OPCPackage` 与 `XSSFReader` 逐 Sheet 启动 JDK SAX 解析；首列作为行标记（默认开始 `ATTRIBUTE`、结束 `COMPLETE`、忽略 `IGNORE`，支持构造参数扩展），根据表头列名反射绑定字段并通过 `ConversionUtility.convert` 写入，无需 setter 或 `@ExcelProperty`。
- 相关：实现 `FormatAdapter`，委托 `ConversionUtility`、`ReflectionUtility`。

**ExcelJsonConverter**（子包 `com.jstarcraft.core.resource.format.excel`）
- 角色：EasyExcel `Converter<Object>` 实现类，用于 `@ExcelProperty(converter = ExcelJsonConverter.class)`。
- 职责：经 `JsonUtility` 按字段泛型类型在单元格 JSON 字符串与 Java 对象间双向转换。
- 相关：配合 `XlsFormatAdapter` 使用。

## 3. 协作关系

1. `XlsFormatAdapter`：`ResourceManager.load()` → `EasyExcel.read(...).doReadAll()` → `ExcelFormatListener.invoke()`（复杂列经 `ExcelJsonConverter` 反序列化）→ 返回结果列表迭代器。
2. `XlsxFormatAdapter`：`ResourceManager.load()` → `XSSFReader.getSheetsData()` 逐页交由内部 `XlsxProcessor` 按首列标记解析表头与数据行、反射实例化赋值 → 汇总全部 Sheet 返回迭代器。

## 4. 设计决策

- 决策：并存 EasyExcel（`XlsFormatAdapter`）与 POI SAX 事件流（`XlsxFormatAdapter`）两套 Excel 解析实现。依据：`XlsFormatAdapter.java`、`XlsxFormatAdapter.java` 及 `resource-api` 的 `resource.txt`（收录 EasyExcel 文档与 POI 防大文件内存溢出参考）。理由：SAX 事件流避免大表格 OOM，EasyExcel 提供注解映射与自定义转换器。日期：未记录（2026-12-14 扫描确认仍生效）。
