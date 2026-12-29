# com.jstarcraft.core.common.selection 契约（MODULE.md）

> 动这个模块之前阅读。只写长期稳定的内容：核心接口、核心类的职责与关系，仍然生效的设计决策。未处置的问题放同目录的 ISSUES.md。

## 1. 定位与边界

- 本模块提供统一的查询选择器抽象，并把四种查询语言适配到它：CSS（HTML 元素）、JSONPath（JSON 文档）、正则表达式（任意文本）、XPath（HTML/XML 文档、文件树、Swing 组件树、主题树）。
- 本模块只负责查询编译与在给定内容上求值，不负责 HTML/JSON 文档的解析建模与序列化（由 jsoup、Jodd、各 JSON 库承担），也不提供选择器工厂或注册机制。
- 包内笔记 jmespath.txt 记录 JMESPath 的参考链接，该查询语言暂无对应代码。

## 2. 核心接口与核心类

**QuerySelector**
- 角色：全部选择器的根接口，泛型 T 为被查询内容类型。
- 职责：selectMultiple(T) 返回全部命中；selectSingle(T) 由 default 实现取首个命中；getQuery() 返回原始查询串。
- 相关：AbstractSelector 实现它，各语言子包的抽象类再继承 AbstractSelector。

**AbstractSelector**
- 角色：所有选择器的抽象基类。
- 职责：保存构造传入的查询串并实现 getQuery()；子类只需实现 selectMultiple。
- 相关：CssSelector、JsonPathSelector、XpathSelector、RegularSelector、JoddCssSelector 的直接父类。

### css 子包

CssSelector 是 CSS 语言级抽象类，仅把查询串传给 AbstractSelector；JsoupCssSelector 继承它。

| 类名 | 一句话职责 |
| --- | --- |
| JsoupCssSelector | 基于 jsoup：QueryParser 预编译为 Evaluator，selectMultiple 委托 Selector.select，内容类型 org.jsoup.nodes.Element。 |
| JoddCssSelector | 基于 Jodd lagarto：CSSelly 预编译，经 NodeSelector.select 求值，内容类型 jodd.lagarto.dom.Node；直接继承 AbstractSelector，不经过 CssSelector。 |

### jsonpath 子包

JsonPathSelector 是 JSONPath 语言级抽象类，仅把查询串传给 AbstractSelector。

| 类名 | 一句话职责 |
| --- | --- |
| JaywayJsonPathSelector | 基于 Jayway json-path：PathCompiler 预编译，求值后反射读取 EvaluationContextImpl.valueResult 获得结果数组；构造可传 Jayway JsonProvider，从而适配 Gson、Jackson、Jettison、json-org、json-smart 等后端（见 JsonPathTestCase）。 |
| JsonSurferJsonPathSelector | 基于 JsonSurfer 流式求值，内容为 JSON 字符串，命中值收集为字符串（字符序列补引号）。 |
| SnackJsonPathSelector | 基于 snack3，内容类型 ONode；结果为数组时返回 ary()，否则返回单元素列表。 |

jsonpath.hocon 子包：面向 Typesafe Config（HOCON）的适配骨架。TypesafeConfigArray 实现 ConfigList，TypesafeConfigObject 实现 ConfigObject，TypesafeJsonProvider 是空类；三个类的方法体目前均为 TODO 存根（返回 null/0/false），主代码与测试均未引用。

### regular 子包

**RegularSelector**
- 角色：正则选择器，唯一不依赖第三方库的实现，内容类型 String。
- 职责：构造时用 Pattern.compile 编译查询（可带 flag）并记录分组号 group；selectSingle/selectMultiple 返回该分组的首个/全部匹配；matchContent 返回原始 Matcher。
- 相关：直接继承 AbstractSelector。

### xpath 子包

XpathSelector 是 XPath 语言级抽象类，仅把查询串传给 AbstractSelector。

| 类名 | 一句话职责 |
| --- | --- |
| JaxenXpathSelector | 基于 Jaxen：构造接受任意 Navigator，求值委托 BaseXPath.selectNodes；与四个数据源子包配合使用。 |
| SeimiXpathSelector | 基于 JsoupXpath（SeimiCrawler）：ANTLR 预解析查询，XpathProcessor 在 jsoup Elements 上求值，各类 XValue 归一为 JXNode 列表。 |
| XsoupXpathSelector | 基于 Xsoup：Xsoup.compile 预编译为 XPathEvaluator，内容类型 jsoup Element。 |

### xpath.file、xpath.html、xpath.mind、xpath.swing

四个子包是同一套模式：为 Jaxen 提供不同数据源的 Navigator，把任意树映射为 Jaxen 可遍历的文档模型。每个子包含三类角色：XxxXPath 继承 BaseXPath，构造时绑定本子包 XxxNavigator 的单例（getInstance）；XxxNavigator 继承 DefaultNavigator 并实现 NamedAccessNavigator，提供节点判定（isElement/isAttribute/isDocument 等）与 child/attribute/parent 轴迭代器；XxxNode 抽象节点持有 parent/name/value，XxxComponentNode 表示元素（根节点 isDocument，其余 isElement），XxxAttributeNode 表示属性。

| 子包 | 数据源 | 元素 | 属性 |
| --- | --- | --- | --- |
| file | java.io.File 目录树 | File | File 的 Bean 属性（PropertyDescriptor） |
| html | jsoup DOM | jsoup Node（含 Document、TextNode、Comment） | jsoup Attribute |
| mind | Topic 接口主题树（getTitle/getChildren） | Topic 实现 | PropertyDescriptor（取自 File.class 的 Bean 属性） |
| swing | AWT Container/Component 组件树 | Component（节点名取类 SimpleName） | 组件类的 Bean 属性（PropertyDescriptor） |

## 3. 协作关系

一次典型的 XPath 查询（见 XpathTestCase）：

1. 使用方准备内容：jsoup 解析 HTML 得到 Document，包装为 HtmlElementNode 作为文档根。
2. 构造选择器：new JaxenXpathSelector<>("//@id", HtmlNavigator.getInstance())，构造即完成编译（BaseXPath）。
3. selectMultiple 触发 BaseXPath.selectNodes，Jaxen 通过 HtmlNavigator 的轴迭代器遍历节点树完成匹配并返回命中列表。
4. selectSingle 由接口 default 实现取首个命中。

CSS、JSONPath、正则的流程一致：构造选择器（编译查询）、selectMultiple 求值、取结果，差异只在委托的第三方引擎与内容类型。

## 4. 设计决策

- 每种查询语言一个语言级抽象类（CssSelector、JsonPathSelector、XpathSelector），同一语言的多个第三方实现并存；依据：包结构与类继承关系。日期：未记录（2026-12-14 扫描确认仍生效）。
- 选择器在构造时编译查询、在 selectMultiple 时求值，同一选择器可重复使用；依据：各类构造函数与 selectMultiple 实现。日期：未记录（2026-12-14 扫描确认仍生效）。
- 第三方库（jsoup、jodd-lagarto、json-path、jsurfer、snack3、jaxen、JsoupXpath、xsoup、typesafe config）全部声明为 optional，使用方按所选语言自行引入；依据：jstarcraft-core-common/pom.xml 的「选择项依赖」注释段。日期：未记录（2026-12-14 扫描确认仍生效）。
- XPath 能力通过自定义 Navigator 从 XML 扩展到非 XML 树（文件、HTML、主题、Swing 组件）；依据：xpath 下四个同构子包与 xpath.txt 收录的 Jaxen 参考链接。日期：未记录（2026-12-14 扫描确认仍生效）。
