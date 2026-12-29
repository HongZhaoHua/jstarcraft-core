# jstarcraft-core-script（PROJECT.md）

> 动这个子项目之前阅读。只写长期稳定的内容：子项目的定位、结构、依赖。类的职责放各模块的 MODULE.md，未处置的问题放各模块的 ISSUES.md。

## 1. 定位

多语言动态脚本执行子项目，为 JStarCraft Core 提供统一的 Java 类/方法导入上下文（`ScriptContext`）、表达式求值（`ScriptExpression`）与函数调用（`ScriptFunction`）抽象，覆盖 8 种脚本语言引擎。

## 2. 结构

- `com.jstarcraft.core.script`：`ScriptContext`、`ScriptExpression`、`ScriptFunction`，契约见 [MODULE.md](src/main/java/com/jstarcraft/core/script/MODULE.md)。
- `com.jstarcraft.core.script.exception`：异常体系 `ScriptException`、`ScriptContextException`、`ScriptExpressionException`、`ScriptScopeException`。
- 已实现的 8 个语言子包：`beanshell`、`groovy`、`js`、`kotlin`、`lua`、`mvel`、`python`、`ruby`（每包提供 `XxxExpression`、`XxxFunction` 与同名笔记）。
- 仅有笔记、暂无代码的目录：`com.jstarcraft.core.script.aviator`、`julia`、`php`（各仅含同名 `.txt`），以及 `com.jstarcraft.core.expression`（仅含 `expression.txt`）。

## 3. 依赖

- 项目内依赖：`com.jstarcraft:jstarcraft-core-common:1.0`。
- 外部 optional 依赖（版本由根 `pom.xml` 管理，使用对应语言时由使用方自行引入）：`org.apache-extras.beanshell:bsh:2.0b6`、`org.codehaus.groovy:groovy-all:2.4.16`、`org.jetbrains.kotlin:kotlin-scripting-jsr223:1.4.21`、`org.luaj:luaj-jse:3.0.1`、`org.mvel:mvel2:2.4.4.Final`、`org.python:jython-standalone:2.7.1`、`org.jruby:jruby-complete:9.2.11.1`。
- JavaScript（`js`）使用 JDK 8 内置 Nashorn（`nashorn`）引擎，无额外外部依赖。
- 测试依赖：`junit:4.13.1`、`spring-test:5.3.13`、`org.antlr:antlr4:4.8-1`、`log4j-slf4j-impl:2.18.0`、`log4j-jcl:2.18.0`。
- 被谁依赖：无。

## 4. 构建与运行

- Maven 坐标：`com.jstarcraft:jstarcraft-core-script:1.0`（`packaging=jar`）。
- 单独构建：仓库根目录执行 `mvn -pl jstarcraft-core-script -am test-compile`。
- 运行测试：JUnit 4（`ScriptTestSuite`），无需外部中间件。Jython 需配置 `-Dpython.console.encoding=utf-8`（见 `python.txt`）；Java 11+ 运行 Lua 需添加 `--add-exports java.base/jdk.internal.loader=ALL-UNNAMED`（见 `ScriptTestSuite` 注释）；测试包 `com.jstarcraft.core.antlr` 含由 `Calculator.g4` 生成的 ANTLR 类及 `AntlrTestCase`。
- 对外入口：构造 `ScriptContext`，再实例化对应语言的 `XxxExpression` 或 `XxxFunction` 并调用 `doWith`。
