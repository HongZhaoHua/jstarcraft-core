# com.jstarcraft.core.common.reflection 契约（MODULE.md）

> 动这个模块之前阅读。只写长期稳定的内容：核心接口、核心类的职责与关系，仍然生效的设计决策。未处置的问题放同目录的 ISSUES.md。

## 1. 定位与边界

类型与反射工具：java.lang.reflect.Type 的字符串解析与泛型推断（TypeUtility 加 ANTLR 生成代码）、字段方法查找与实例化（ReflectionUtility）、类型规范分类（Specification）。
不负责：字节码增强与代理生成。

## 2. 核心接口与核心类

**TypeUtility**
- 角色：Type 处理统一入口，继承 org.apache.commons.lang3.reflect.TypeUtils。
- 职责：refineType(fromType, toType, context...) 沿父类与接口链解析出 toType 的参数化类型，泛型变量与通配符用 context 补位；typeVariable(declaration, name, bounds...) 构造 TypeVariable（内部类 TypeVariableImpl）；type2String/string2Type 在 Type 与字符串间互转，string2Type 经 TypeLexer/TypeParser 解析。
- 相关：codec 与 storage-api 的元数据解析。

**ReflectionUtility**
- 角色：反射工具，抽象类，继承 org.springframework.util.ReflectionUtils。
- 职责：getField(s)/getMethod 沿继承链查找；uniqueField/uniqueMethod 取类中唯一的指定注解成员，findFields/findMethods 取全部；getInstance 反射实例化；copyInstance 在同构对象间复制属性；getPropertyDescriptors 取属性描述符。
- 相关：codec、storage-api 使用。

**Specification**
- 角色：类型规范枚举，共 11 个值（ARRAY/BOOLEAN/COLLECTION/ENUMERATION/INSTANT/MAP/NUMBER/OBJECT/STRING/TYPE/VOID）。
- 职责：getSpecification(Type) 先查静态精确类型表，再按 isAssignableFrom 匹配动态表，缺省 OBJECT。
- 相关：codec 按规范选择转换器，storage-api 引用。

**TypeLexer / TypeParser / TypeBaseListener / TypeBaseVisitor / TypeListener / TypeVisitor**
- 角色：ANTLR 4.8 由 src/main/resources/antlr/Type.g4 生成后提交进仓库的代码，文件头注明 Generated from Type.g4 by ANTLR 4.8，包内附带 Type.interp 与 Type.tokens。
- 职责：解析数组（[]）、泛型（<>）、通配符（? extends/super）、类型变量的 Type 字符串文法。
- 相关：TypeUtility.string2Type 以 TypeLexer 加 TypeParser 加 TypeBaseVisitor 组合完成解析。

## 3. 协作关系

一次典型过程：使用方给出类型字符串（如 java.util.Map<java.lang.String, java.lang.Integer>[]）→ TypeUtility.string2Type 中 TypeLexer 分词 → TypeParser 按文法生成语法树 → TypeBaseVisitor<Type> 把语法树转为 java.lang.reflect.Type。refineType 用于已知原始类型与目标父类型时推断泛型实参，TypeUtilityTestCase 以 fastutil 集合（如 Byte2ObjectOpenHashMap 对 Map）验证。codec 与 storage-api 消费 TypeUtility、Specification、ReflectionUtility 完成编解码与存储映射的字段解析。

## 4. 设计决策

- ANTLR 生成代码直接提交仓库，语法源 Type.g4 与 .interp/.tokens 一并存放在包内与 resources 下；依据：生成文件头与 src/main/resources/antlr/Type.g4；理由：代码与笔记中未说明。
- Specification 采用静态精确表加动态 isAssignableFrom 的两级匹配；依据：Specification.getSpecification()；理由：代码与笔记中未说明。
