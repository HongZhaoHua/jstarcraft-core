# com.jstarcraft.core.storage.hibernate 契约（MODULE.md）

> 动这个模块之前阅读。只写长期稳定的内容：核心接口、核心类的职责与关系，仍然生效的设计决策。未处置的问题放同目录的 ISSUES.md。

## 1. 定位与边界

本模块是 `StorageAccessor` 在 Hibernate 5 上的关系型实现（子项目级信息见 [PROJECT.md](../../../../../../../../PROJECT.md)）：以 JPA 注解声明实体与索引，以 HQL 和 JPA Criteria 表达契约查询，经 Spring ORM 的 `HibernateTemplate` 执行。不负责实体的注解定义与建表脚本（由使用方的 ORM 映射决定），不提供自定义 Spring XML 命名空间，也不管理数据源。

## 2. 核心接口与核心类

**HibernateAccessor**
- 角色：`StorageAccessor` 的 Hibernate 实现，使用方直接以 bean 声明的入口。
- 职责：构造时从 `EntityManagerFactory` 的 `MetamodelImplementor` 遍历全部 `EntityPersister`，为每个实体建 `HibernateMetadata`，并预生成删除、最大/最小主键三类 HQL 缓存；全部会话操作经 `HibernateTemplate.executeWithNativeSession` 执行；按索引查询按 `ConditionType` 拼 HQL（Between/Equal/Higher/In/Lower/Unequal，In 展开占位符）；交集/并集/计数/迭代走 JPA Criteria（`criteriaBuilder.equal` 组合 and/or）；`iterate*` 用 `scroll()` 游标，fetchSize 1000、只读、无锁；另提供命名查询出口 `queryDatas` / `uniqueData` / `modifyDatas`。类级 `@Transactional`。
- 相关：持有 `HibernateTemplate` 与 `HibernateMetadata` 映射；事务由 Spring 声明式事务接管。

**HibernateMetadata**
- 角色：`StorageMetadata` 的 Hibernate/JPA 实现。
- 职责：反射扫描实体字段：`@Id` / `@EmbeddedId` 定主键，`@Version` 定版本字段，`@Table(indexes)` 提取索引列集合；字段类型归一为 String/枚举/List/Date/Map 档位；`getFields` 返回名称-类型映射。
- 相关：由 `HibernateAccessor` 构造期创建并缓存。

**Camel2SnakeStrategy**
- 角色：Hibernate `PhysicalNamingStrategy` 实现。
- 职责：把逻辑名（表、列、schema、catalog、sequence）统一转成蛇形物理名，小写、点转下划线、驼峰边界插下划线。
- 相关：由使用方配到 `LocalSessionFactoryBean.physicalNamingStrategy`；与 `mybatis` 子项目的列名换算规则一致。

**JsonType**
- 角色：Hibernate `UserType`，JSON 列映射。
- 职责：写库时把任意对象序列化为 JSON 存 TEXT 列；读库时按实体字段上 `@Type(JsonType)` 的泛型反序列化，列名到字段名的对应经反射并缓存。
- 相关：实体字段以 `@Type(JsonType.class)` 声明；依赖 common 的 `JsonUtility`。

**ZipJsonType**
- 角色：Hibernate `UserType`，压缩 JSON 列映射。
- 职责：与 `JsonType` 同型，但 JSON 经 `PressUtility` 压缩后存 BLOB 列，读时解压再反序列化。
- 相关：实体字段以 `@Type(ZipJsonType.class)` 声明。

## 3. 协作关系

一次典型使用过程：

1. 使用方配 `LocalSessionFactoryBean`（`packagesToScan` 扫描实体，可挂 `Camel2SnakeStrategy` 做蛇形物理命名）与 `HibernateTransactionManager`。
2. 以 `<bean>` 构造 `HibernateAccessor`，传入 SessionFactory；构造期完成元信息扫描与 HQL 预生成。
3. 增删查改与索引条件查询生成 HQL 交给 `HibernateTemplate`；交集、并集、计数与迭代生成 Criteria。
4. 迭代遍历经 scroll 游标逐条回调 `StorageIterator`；异常包装为 `StorageException`。
5. 复杂对象字段由 `JsonType` / `ZipJsonType` 在读写时序列化/反序列化，使用方无感。

## 4. 设计决策

- 索引、主键、版本语义直接复用 JPA 注解（`@Id` / `@EmbeddedId` / `@Version` / `@Table(indexes)`），不引入自有注解。理由：代码结构（HibernateMetadata 的字段扫描逻辑）。日期：未记录（2026-12-14 扫描确认仍生效）。
- 物理命名策略可插拔，提供驼峰转蛇形的 `Camel2SnakeStrategy`。理由：代码结构（实现 `PhysicalNamingStrategy`）与 hibernate.txt 中 PhysicalNamingStrategy 的参考链接。日期：未记录（2026-12-14 扫描确认仍生效）。
- 复杂对象字段以 JSON（TEXT）或压缩 JSON（BLOB）落库，由 `JsonType` / `ZipJsonType` 承担序列化。理由：代码结构（两个 UserType 的 nullSafeGet / nullSafeSet）。日期：未记录（2026-12-14 扫描确认仍生效）。
- 会话与事务委托 Spring：`HibernateTemplate` 执行会话操作，事务靠类级 `@Transactional` 加 Spring 事务管理。理由：代码结构（HibernateAccessor 的 template 字段与注解）。日期：未记录（2026-12-14 扫描确认仍生效）。
