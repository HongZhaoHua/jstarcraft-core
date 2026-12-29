# jstarcraft-core-common（PROJECT.md）

> 动这个子项目之前阅读。只写长期稳定的内容：子项目的定位、结构、依赖。类的职责放各模块的 MODULE.md，未处置的问题放各模块的 ISSUES.md。

## 1. 定位

JStarCraft Core 的最底层通用子项目：提供全仓库复用的静态工具类与基础构件（反射、哈希、标识、配置项、位图、布隆过滤器、元组等）。它是依赖图的根，被 codec、storage-api、io、monitor、script 直接依赖，并经由它们传递到其余全部子项目。

## 2. 结构

单一 jar，无嵌套子项目。生效代码在 `src/main/java/com/jstarcraft/core` 的两个模块：

- [common](src/main/java/com/jstarcraft/core/common/MODULE.md)：基础构件层，19 个子包，见其"包一览表"。
- [utility](src/main/java/com/jstarcraft/core/utility/MODULE.md)：通用工具类与基础数据结构。

`com.jstarcraft.core` 顶层包与 `common.instantiation`、`common.net`、`common.schedule` 三个子包仅有作者笔记（txt），暂无代码。

## 3. 依赖

项目内无依赖。外部依赖版本由根 `pom.xml` 的 dependencyManagement 统一管理，按"包 ↔ 外部库"对应：

- 非 optional：commons-lang3 3.11、commons-text 1.6、commons-codec 1.12、commons-beanutils 1.9.4、commons-io 2.11.0（utility 各工具基类）；antlr4 4.8-1（reflection）；fastutil 8.2.2（tuple）；jackson 2.13.3 与 commons-csv 1.6（conversion）；cron-utils 9.2.0（instant）；spring-context、spring-aop 5.3.13 与 aspectjweaver 1.9.3（conversion、lockable、reflection）；jaxb-api 2.3.1；jdk.tools 1.8（system 范围，compilation 需要 `JAVA_HOME/lib/tools.jar`）；concurrentlinkedhashmap-lru 1.4.2。
- optional（使用对应功能时由使用方自行引入）：redisson 3.17.4、curator-recipes 5.1.0（identification）；time4j-base 5.6、threeten-extra 1.7.1（instant）；commons-compress 1.21、xz 1.8、junrar 7.5.2（utility 压缩）；commons-configuration2 2.8.0、typesafe config 1.4.1、night-config 3.6.3、tomlj 1.0.0（configuration）；jsoup 1.15.2、jodd-lagarto 6.0.5（CSS）、json-path 2.4.0、jsurfer 1.6.1、snack3 3.1.7.3（JSONPath）、jaxen 1.2.0、JsoupXpath 2.5.1、xsoup 0.3.2、dom4j 2.1.3、jdom2 2.0.6.1、xom 1.3.5（XPath），后三组均对应 selection。
- 被谁依赖：codec、storage-api、io、monitor、script（compile 作用域）；cache、communication、event、transaction 经传递依赖使用。

## 4. 构建与运行

- 坐标：`com.jstarcraft:jstarcraft-core-common:1.0`，jar。
- 仓库根目录单独构建：`mvn -pl jstarcraft-core-common -am <目标>`；跑单个测试套件：`mvn -pl jstarcraft-core-common -am test -Dtest=<套件类名> -DfailIfNoTests=false`。
- 测试为 JUnit 4，部分以 XxxTestSuite 聚合（BloomFilterTestSuite、IdentityTestSuite、DateTimeExpressionTestSuite）。Redis 与 ZooKeeper 用例分别用 embedded-redis 和 curator-test 的 TestingServer 内嵌启动，不需要外部服务。
- 对外入口：无 Spring XML 命名空间；使用方直接调用静态工具类（StringUtility、TypeUtility 等）或实现 common 各包的接口。
