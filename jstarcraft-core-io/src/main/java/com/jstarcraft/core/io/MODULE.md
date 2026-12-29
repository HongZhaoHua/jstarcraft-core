# com.jstarcraft.core.io 契约（MODULE.md）

> 动这个模块之前阅读。只写长期稳定的内容：核心接口、核心类的职责与关系，仍然生效的设计决策。未处置的问题放同目录的 ISSUES.md。

## 1. 定位与边界

本模块（含 disk、git、hdfs、zookeeper、exception 子包）负责：以 `StreamManager` 契约统一"按路径对流资源的保存、废弃、检测、读取、遍历与取更新时间"六种操作，并基于不同存储介质提供实现。不负责：流的业务内容解释、存储介质的连接建立（使用方构造实现时传入目录、`Git`、`FileSystem` 或 `CuratorFramework` 对象）、目录级资源（各实现只把文件视为资源）。所在子项目整体的结构、依赖与构建见 [PROJECT.md](../../../../../../../PROJECT.md)。

## 2. 核心接口与核心类

**StreamManager**
- 角色：流资源管理的统一契约，模块对外接口。
- 职责：六个方法——`saveResource(path, stream)` 保存、`waiveResource(path)` 废弃、`haveResource(path)` 检测、`retrieveResource(path)` 读取、`iterateResources(path)` 深度遍历该路径下的资源路径、`getUpdatedAt(path)` 取最后修改时间（毫秒）。
- 相关：disk、git、hdfs、zookeeper 四个实现包各自实现它。

**StreamException**
- 角色：模块异常根。
- 职责：`RuntimeException` 子类，四个标准构造器；实现类把底层 IO 异常统一包装后抛出。
- 相关：`DiskStreamManager`、`GitLocalStreamManager`、`HdfsStreamManager` 抛出。

各实现（实现 — 依托 — 路径基准）：

| 实现 | 依托 | 说明 |
| --- | --- | --- |
| disk.DiskStreamManager | 本地目录 `File` | 写文件、删文件、`FileUtils.iterateFiles` 遍历；无需外部依赖 |
| git.GitLocalStreamManager | JGit `Git` 对象 | 以仓库工作区为根；`saveResource`/`waiveResource` 在写删后执行 `git.add` + `git.commit`（提交信息为"创建文件:/删除文件:名"），读取与遍历直接走文件系统 |
| hdfs.HdfsStreamManager | Hadoop `FileSystem` | 以构造器传入的目录为根前缀拼 `org.apache.hadoop.fs.Path`；存在性、是否文件判断与遍历经 `FileStatus`/`RemoteIterator` |
| zookeeper.ZooKeeperStreamManager | Curator `CuratorFramework` | 仅 `getUpdatedAt` 有实现（`checkExists().forPath(目录+path)` 取 `Stat.getMtime`），其余方法为空实现 |

依赖与 optional 的对应关系：disk 实现只用 JDK 与 commons-io（由 hadoop-common 传递提供）；git 实现用到 org.eclipse.jgit；hdfs 实现用到 hadoop-common；zookeeper 实现用到 curator-framework 与 org.apache.zookeeper。commons-net、svnkit 分别为 ftp、svn 包预留，当前没有对应实现，因此全部外部依赖都标记 `<optional>true</optional>`，不传递给使用方。

## 3. 协作关系

1. 使用方按存储介质构造一个 `StreamManager` 实现（如 `new DiskStreamManager(目录)`、`new GitLocalStreamManager(git)`、`new HdfsStreamManager(fileSystem, 目录)`、`new ZooKeeperStreamManager(curator, 目录)`）。
2. 写路径：`saveResource` 把 `InputStream` 按 1024 字节缓冲复制到目标（disk/git 先建父目录），git 实现随后提交；`waiveResource` 删除目标，git 实现删除后提交，目标不存在时抛 `FileNotFoundException` 包装的 `StreamException`。
3. 读路径：`haveResource`/`retrieveResource`/`getUpdatedAt`/`iterateResources` 全部以 path 相对实现根定位；`retrieveResource` 对目录或不存在返回 null，`iterateResources` 返回相对根的路径迭代器，异常统一包成 `StreamException`。
4. 上层 `jstarcraft-core-resource-api` 经这六个方法访问资源，不感知具体介质。

## 4. 设计决策

- 一个接口、按介质拆实现包：六个操作抽象为 `StreamManager`，每种介质一个实现类，实现之间无共享基类（依据：根包仅一个接口、四个实现包的平行结构；理由：代码与笔记中未说明）。
- 外部依赖全部 optional：每种介质对应的客户端库只在用该实现时才需要，因此 commons-net、jgit、hadoop-common、svnkit、curator-framework 都不传递给使用方（依据：子项目 pom 中各依赖的 `<optional>true</optional>` 与实现类的 import 对应关系）。
- git 实现把资源变更直接映射为一次 Git 提交，使资源具备版本历史（依据：`GitLocalStreamManager.saveResource`/`waiveResource` 中的 `git.add`+`git.commit`；日期：未记录，2026-12-14 扫描确认仍生效）。
