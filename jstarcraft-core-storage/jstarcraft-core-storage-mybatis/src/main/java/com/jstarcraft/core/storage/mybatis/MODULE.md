# com.jstarcraft.core.storage.mybatis 契约（MODULE.md）

> 动这个模块之前阅读。只写长期稳定的内容：核心接口、核心类的职责与关系，仍然生效的设计决策。未处置的问题放同目录的 ISSUES.md。

## 1. 定位与边界

本模块是 `StorageAccessor` 在 MyBatis-Plus 3.1.0 上的关系型实现（子项目级信息见 [PROJECT.md](../../../../../../../../PROJECT.md)）：以继承 `BaseMapper` 的 Mapper 接口为注册单位，增删查改走 MyBatis-Plus 内置方法，条件查询与分页翻译为 `QueryWrapper` / `IPage`。不负责 SQL 脚本与建表（表结构由使用方管理，测试里借 hibernate 子项目建表）、不管理数据源与事务（交给 Spring）。子包 `schema` 负责 Spring XML 命名空间装配。

## 2. 核心接口与核心类

**MyBatisAccessor**
- 角色：`StorageAccessor` 的 MyBatis-Plus 实现，使用方经 XML 命名空间或直接构造获得的入口。
- 职责：构造时对每个 Mapper 接口注册到 MyBatis `Configuration` 并建 `MyBatisMetadata`；增删查改委派 `BaseMapper`（`selectById` / `insert` / `deleteById` / `updateById`）；按索引的条件查询把 `ConditionType` 翻译为 `QueryWrapper`（Between/Equal/Higher/In/Lower/Unequal）；交集/并集用 `query.and(...)` / `query.or(...)` 组合等值条件；分页与迭代走 `mapper.selectPage(new Page(page, size), ...)`；`maximumIdentity` / `minimumIdentity` 用缓存的 `MAX({})` / `MIN({})` SQL 片段；`getCaseStrategy` 经 `DatabaseMetaData` 探测库端标识符大小写，用于统一 `selectMaps` 结果键。类级 `@Transactional`。
- 相关：持有 `SqlSessionTemplate` 与 `MyBatisMetadata` 映射；事务由 Spring 声明式事务接管。

**MyBatisMetadata**
- 角色：`StorageMetadata` 的 MyBatis-Plus 实现。
- 职责：从 Mapper 接口的泛型参数取实体类；反射扫描字段：`@TableId` 定主键，MyBatis-Plus `@Version` 定版本字段，`@TableField` 记录字段-列名对应并跳过 `exist=false`；`getColumnName` 优先取 `@TableField` 指定列名，缺省驼峰转蛇形；`getIndexNames` 抛 `UnsupportedOperationException`（MyBatis-Plus 模型没有次键索引概念）。
- 相关：由 `MyBatisAccessor` 构造期创建并缓存，供其取列名与 Mapper 类型。

schema 包三个类以表列出：

| 类名 | 职责 |
| --- | --- |
| MyBatisAccessorFactory | FactoryBean：以 Mapper 接口集合 + SqlSessionTemplate 创建 MyBatisAccessor 单例。 |
| MyBatisXmlParser | 解析 `mybatis:configuration`（属性 `template`）与 `mybatis:scan`，扫描 BaseMapper 接口。 |
| MyBatisXmlHandler | 注册 `configuration` 元素解析器到 Spring 命名空间。 |

## 3. 协作关系

一次典型使用过程：

1. 使用方先配好数据源、`MybatisSqlSessionFactoryBean`（挂分页插件）与 `SqlSessionTemplate`。
2. XML 写 `<mybatis:configuration template="sqlSessionTemplate">` 加 `<mybatis:scan>`，`MyBatisXmlParser` 生成 `MyBatisAccessorFactory`。
3. FactoryBean 创建 `MyBatisAccessor`：Mapper 注册进 MyBatis Configuration，元信息全部建立。
4. 增删查改按 `Class<T>` 找到 `MyBatisMetadata` 的 Mapper 类型，经 `SqlSessionTemplate.getMapper` 拿 `BaseMapper` 执行。
5. 条件查询生成 `QueryWrapper`；`queryIdentities` 查回 `Map` 后按 `getCaseStrategy` 的大小写策略取键；分页查询经分页插件改写 SQL 返回 `IPage` 的 records；迭代即对当页记录逐条回调 `StorageIterator`。

## 4. 设计决策

- 以 Mapper 接口（继承 `BaseMapper`）而非实体为注册与元信息提取单位，实体类从接口泛型参数反推。理由：代码结构（MyBatisMetadata 构造器、MyBatisXmlParser 只收 BaseMapper 接口）。日期：未记录（2026-12-14 扫描确认仍生效）。
- 列名解析规则：`@TableField` 显式指定优先，缺省驼峰转蛇形；与 hibernate 子项目 `Camel2SnakeStrategy` 规则一致。理由：代码结构（MyBatisMetadata.getColumnName / camel2Snake）。日期：未记录（2026-12-14 扫描确认仍生效）。
- 键值映射的大小写适配交给运行时探测：`getCaseStrategy` 读 `DatabaseMetaData` 决定 LOWER/UPPER/MIXED，结果缓存在访问器内。理由：代码结构（MyBatisAccessor.getCaseStrategy 与 queryIdentities 的键换算）。日期：未记录（2026-12-14 扫描确认仍生效）。
- 分页依赖 MyBatis-Plus 的 `PaginationInterceptor`，使用方必须在 SqlSessionFactory 配置该插件。理由：代码结构（`mapper.selectPage`）与测试上下文 `MyBatisAccessorTestCase-context.xml` 的插件配置。日期：未记录（2026-12-14 扫描确认仍生效）。
