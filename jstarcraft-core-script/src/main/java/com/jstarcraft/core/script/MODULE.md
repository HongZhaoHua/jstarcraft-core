# com.jstarcraft.core.script 契约（MODULE.md）

> 动这个模块之前阅读。只写长期稳定的内容：核心接口、核心类的职责与关系，仍然生效的设计决策。未处置的问题放同目录的 ISSUES.md。

## 1. 定位与边界

归属子项目：[jstarcraft-core-script](../../../../../../../PROJECT.md)。本模块（含子包）负责多语言脚本的导入上下文配置、脚本预编译与执行封装（表达式求值、函数调用）及并发调用同步。不负责脚本文本存储、热加载或表达式实例池化管理，也不提供 Spring XML 装配。

## 2. 核心接口与核心类

**ScriptContext**
- 角色：脚本导入上下文配置器。
- 职责：维护 `contextClasses`（别名 → `Class<?>`）与 `contextMethods`（别名 → `Method`），通过 `useClass`/`useClasses`（支持 `PackageScanner` 包扫描）和 `useMethod`/`useMethods` 注册映射；守护两张映射共用命名空间且别名唯一，冲突时抛 `ScriptContextException`；经 `getClasses()`/`getMethods()` 返回拷贝。不管理运行时作用域变量与编译缓存。
- 相关：构造各语言 `XxxExpression`/`XxxFunction` 时传入，用于生成脚本导入语句或写入 MVEL `ParserContext`。

**ScriptExpression**
- 角色：脚本表达式求值接口。
- 职责：定义 `<T> T doWith(Class<T> clazz, Map<String, Object> scope)`，在指定变量作用域下求值并返回结果。
- 相关：由 8 个语言子包的 `XxxExpression` 直接实现（无公共抽象父类）。

**ScriptFunction**
- 角色：脚本函数调用接口。
- 职责：定义 `<T> T doWith(Class<T> clazz, Object... arguments)`，按位置参数调用脚本函数并返回结果。
- 相关：由 8 个语言子包的 `XxxFunction` 直接实现（无公共抽象父类）。

异常子包 `com.jstarcraft.core.script.exception`：`ScriptException`（模块运行时异常根类）派生 `ScriptContextException`（别名冲突）、`ScriptExpressionException`（JSR-223 编译与调用异常包装）、`ScriptScopeException`。

各语言实现均直接实现接口，构造器签名统一为 `(ScriptContext, String)`（表达式）与 `(ScriptContext, String, String name, Class<?>... classes)`（函数）：

| 子包 | 实现类 | 引擎 | Expression 编译缓存与同步 | Function 调用方式与同步 | 语言特性约定 |
|---|---|---|---|---|---|
| `beanshell` | `BeanShellExpression` / `BeanShellFunction` | JSR-223 `beanshell` | 不编译（无 `Compilable`），正则替换别名，`synchronized (engine)` | 构造期 `eval`，`Invocable.invokeFunction`，`doWith` 方法 `synchronized` | 类/方法别名正则替换为简单名 |
| `groovy` | `GroovyExpression` / `GroovyFunction` | JSR-223 `groovy` | 构造期 `compile` 缓存 `CompiledScript`，`synchronized (engine)` | 构造期 `eval`，`Invocable.invokeFunction`，无锁 | `import ... as ...`、`.&` 绑定方法 |
| `js` | `JsExpression` / `JsFunction` | JDK 8 JSR-223 `nashorn` | 构造期 `compile` 缓存 `CompiledScript`，`synchronized (engine)` | 构造期 `eval`，`Invocable.invokeFunction`，无锁 | `var alias = Java.type(...)` |
| `kotlin` | `KotlinExpression` / `KotlinFunction` | JSR-223 `kotlin` | 每实例独立 `ScriptEngine` 并 `compile` 缓存，`doWith` 方法 `synchronized` | 静态 `engine` 构造期 `eval`，`Invocable.invokeFunction`，无锁 | `import ... as ...` |
| `lua` | `LuaExpression` / `LuaFunction` | JSR-223 `luaj` | 构造期 `compile` 缓存 `CompiledScript`，`synchronized (engine)` | 拼接 `return name(argument0,...)` 后 `compile` 缓存，`synchronized (engine)` | `luajava.bindClass(...)` |
| `mvel` | `MvelExpression` / `MvelFunction` | 原生 `MVEL` API | 构造期 `MVEL.compileExpression` 缓存 `Serializable`，无锁 | 拼接 `name(argument0,...)` 编译为 `Serializable`，无锁执行 | 异常直接透传，未包装为 `ScriptExpressionException` |
| `python` | `PythonExpression` / `PythonFunction` | JSR-223 `jython` | 构造期 `compile` 缓存 `CompiledScript`，`synchronized (engine)` | 构造期 `eval`，`Invocable.invokeFunction`，无锁 | 表达式须将返回值赋给 `_data` 变量 |
| `ruby` | `RubyExpression` / `RubyFunction` | JSR-223 `ruby` | 构造期 `compile` 缓存 `CompiledScript`，`synchronized (engine)` | 构造期 `eval`，`Invocable.invokeFunction`，无锁 | 静态块设置 `org.jruby.embed.*` 系统属性 |

## 3. 协作关系

1. 调用方构建 `ScriptContext` 并注册脚本可访问的 Java 类与静态方法别名。
2. 实例化目标语言的 `XxxExpression` 或 `XxxFunction`：构造器读取 `context.getClasses()` 与 `context.getMethods()` 生成导入前导代码（MVEL 写入 `ParserContext`），完成预编译缓存（`Compilable.compile` / `MVEL.compileExpression`）或函数定义加载（`engine.eval`）；JSR-223 的 `ScriptException` 包装为 `ScriptExpressionException`。
3. 调用 `doWith`：JSR-223 表达式在锁内将 `scope` 写入 `ENGINE_SCOPE` `Bindings`、执行 `script.eval`（Python 从引擎上下文读取 `_data`）后清空 `Bindings`；函数经 `Invocable.invokeFunction`（Lua/MVEL 经预编译调用片段绑定 `argument0..N`）执行并返回结果，JSR-223 异常统一包装为 `ScriptExpressionException`。

## 4. 设计决策

- 决策：7 种语言基于 JSR-223（`javax.script`）实现，MVEL 直接调用原生 `MVEL` API；各实现类直接实现 `ScriptExpression`/`ScriptFunction`，不设公共抽象父类。依据：8 个语言子包源码及 `script.txt`。理由：各语言在导入语法、编译接口、返回值约定（如 Python `_data`）及函数调用方式（如 Lua/MVEL 拼接调用表达式）上存在差异。日期：未记录（2026-12-14 扫描确认仍生效）。
- 决策：JSR-223 表达式共享 `static ScriptEngine` 与 `ENGINE_SCOPE` `Bindings`（`KotlinExpression` 改为每实例独立 `ScriptEngine`），执行时加锁并在完成后 `attributes.clear()`。依据：各 `XxxExpression.java` 及 `BeanShellExpression.java` 注释“BshScriptEngine似乎为非线程安全”。理由：保障多线程并发调用同一引擎或表达式实例时变量不串扰。日期：未记录（2026-12-14 扫描确认仍生效）。
- 决策：`BeanShellExpression` 与 `BeanShellFunction` 通过正则替换脚本文本中的类别名与方法别名，且 `BeanShellExpression` 不经 `Compilable` 预编译。依据：`BeanShellExpression.java` 注释“注意:BshScriptEngine在2.0b6版本没有支持Compilable接口”与 `beanshell.txt`。理由：适配 BeanShell 2.0b6 不支持 `Compilable` 与别名导入语法的限制。日期：未记录（2026-12-14 扫描确认仍生效）。
