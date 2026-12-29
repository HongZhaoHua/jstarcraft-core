# com.jstarcraft.core.common.configuration 契约（MODULE.md）

> 动这个模块之前阅读。只写长期稳定的内容：核心接口、核心类的职责与关系，仍然生效的设计决策。未处置的问题放同目录的 ISSUES.md。

## 1. 定位与边界

配置项读取抽象：Configurator 根接口加 string/type 两族实现，把 Map、Properties、ResourceBundle、JSON、XML、YAML、TOML、HOCON、Apache Configuration2 等来源统一为 getXxx(key[, instead]) 访问。
不负责：配置的写入与持久化；Spring 属性体系。

## 2. 核心接口与核心类

**Configurator**
- 角色：配置器根接口。
- 职责：每种类型提供 getXxx(key) 与 getXxx(key, instead) 一对方法，另有 getKeys()；类型覆盖 BigDecimal/BigInteger/Boolean/Byte/Character/Double/枚举/Float/Integer/Long/Short/String。
- 相关：StringConfigurator 与 TypeConfigurator 两条细化路径的根。

**StringConfigurator**
- 角色：字符串来源配置器接口。
- 职责：只抽象 getString/getKeys，其余类型全部由 default 方法从字符串解析，空白值返回 instead。
- 相关：string 子包 7 个实现。

**TypeConfigurator**
- 角色：类型化来源配置器接口。
- 职责：抽象各类型化 getter，无参版本以 default 方法委托到带 instead 的版本。
- 相关：type 子包 3 个实现。

| 实现 | 来源 |
| --- | --- |
| string.MapConfigurator / string.PropertyConfigurator / string.BundleConfigurator | Map / Properties / ResourceBundle |
| string.JsonConfigurator / string.YamlConfigurator | common 子项目 conversion 模块的 JsonUtility / YamlUtility |
| string.XmlConfigurator / string.TomlConfigurator | javax.xml 直接解析 / tomlj（optional） |
| type.ApacheConfigurator | commons-configuration2（optional） |
| type.HoconConfigurator | typesafe config（optional） |
| type.NightConfigurator | night-config 的 toml/hocon（optional） |

## 3. 协作关系

各实现把对应来源适配为统一 Configurator 后交给使用方按 key 读取；JsonConfigurator/YamlConfigurator 借 conversion 包的序列化工具与 reflection 的 TypeUtility 做类型转换。XmlConfiguratorTestCase 演示从 XML 文本构建。

## 4. 设计决策

- 以接口 default 方法在 StringConfigurator 上共享"字符串→类型"解析，新增字符串来源只需实现 getString/getKeys；依据：StringConfigurator 全部 default 实现；理由：代码与笔记中未说明（option.txt 为参考链接）。
