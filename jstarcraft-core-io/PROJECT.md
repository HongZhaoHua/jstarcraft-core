# jstarcraft-core-io（PROJECT.md）

> 动这个子项目之前阅读。只写长期稳定的内容：子项目的定位、结构、依赖。类的职责放各模块的 MODULE.md，未处置的问题放各模块的 ISSUES.md。

## 1. 定位

流资源管理子项目。`StreamManager` 接口把"按路径保存、废弃、检测、读取、遍历流资源以及获取更新时间"抽象成六个方法，提供本地磁盘、JGit 本地仓库、Hadoop HDFS、ZooKeeper（Curator）四个实现，让上层（`jstarcraft-core-resource-api`）以同一方式存取不同存储介质上的资源。

## 2. 结构

生效代码在本子项目 `src` 下，主代码包：

- 根包 `com.jstarcraft.core.io`：`StreamManager` 接口。
- `disk`：`DiskStreamManager`，本地目录。
- `git`：`GitLocalStreamManager`，JGit 本地仓库（保存/删除即提交）。
- `hdfs`：`HdfsStreamManager`，Hadoop `FileSystem`。
- `zookeeper`：`ZooKeeperStreamManager`，Curator `CuratorFramework`。
- `exception`：`StreamException`。

`fastdfs`、`ftp`、`svn` 三个包只有笔记（fastdfs.txt、ftp.txt、svn.txt），暂无代码。

模块内各包的核心类与协作关系见 [MODULE.md](src/main/java/com/jstarcraft/core/io/MODULE.md)。

## 3. 依赖

- 项目内：compile 依赖 `jstarcraft-core-common`。
- 外部（全部 optional，使用对应实现时由使用方自行引入）：commons-net 3.8.0（FTP 预留）、org.eclipse.jgit 5.12.0.202106070339-r、hadoop-common 3.2.4、svnkit 1.10.3（SVN 预留）、curator-framework 5.1.0（版本由仓库根 pom 管理）。`DiskStreamManager`/`GitLocalStreamManager` 用到的 commons-io 由 hadoop-common 传递提供。
- 被谁依赖：`jstarcraft-core-resource-api`（compile）；聚合器 `jstarcraft-core-resource` 的 pom 在 dependencyManagement 中管理本子项目版本。

## 4. 构建与运行

- Maven 坐标：`com.jstarcraft:jstarcraft-core-io:1.0`（jar）。
- 单独构建：仓库根目录执行 `mvn -pl jstarcraft-core-io -am <目标>`。
- 测试：JUnit 4。`StreamManagerTestCase` 是抽象基类（保存/检测/遍历/读取/废弃一组用例），`DiskStreamManagerTestCase` 用本地目录，`HdfsStreamManagerTestCase` 用 Hadoop `RawLocalFileSystem`（本地文件系统，不需要 Hadoop 集群），`git/GitLocalStreamManagerTest`（该测试类以 `Test` 结尾，不是 `TestCase`）在临时目录 `Git.init()` 建本地仓库。全部测试不需要外部服务。
- 对外入口：`StreamManager` 接口与四个实现类的构造器；`jstarcraft-core-resource-api` 是它在仓库内的使用方。
