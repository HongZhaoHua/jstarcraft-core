# com.jstarcraft.core.common.lockable 契约（MODULE.md）

> 动这个模块之前阅读。只写长期稳定的内容：核心接口、核心类的职责与关系，仍然生效的设计决策。未处置的问题放同目录的 ISSUES.md。
> 所在子项目的整体定位与依赖见 [PROJECT.md](../../../../../../../../PROJECT.md)。

## 1. 定位与边界

本模块负责方法级并发互斥：通过 `@LockableMethod` 注解加 AspectJ 切面，为任意方法按调用参数加锁。提供两种策略：链锁（把参数排序后依次加锁，避免交叉加锁死锁）与哈希锁（把参数哈希取模到固定锁数组）。本模块只做进程内互斥，不涉及分布式锁，也不定义业务上的锁语义。

## 2. 核心接口与核心类

**Lockable**
- 角色：锁的统一抽象，继承 `AutoCloseable`。
- 职责：`open()` 加锁、`close()` 释放锁，配合 try-with-resources 使用。守护不变量：open 与 close 严格成对。
- 相关：`ChainLockable`、`HashLockable` 的公共接口；`LockableStrategy.getLock` 的返回类型。

**LockableMethod**
- 角色：方法级注解，切面的触发点。
- 职责：指定锁策略类型 `strategy()`；`value()` 区分强制锁与非强制锁（非强制锁在同线程重入时不再重复加锁）。
- 相关：被 `LockableAspect` 拦截；`strategy()` 指向 `LockableStrategy` 实现。

**LockableAspect**
- 角色：`@Aspect` 切面，本模块的装配入口。
- 职责：`@Around("@annotation(lock4Method)")` 拦截标注方法；按 `Method` 维度双检锁缓存 `LockableStrategy` 实例（经 `ReflectionUtility.getInstance(clazz, method)` 构造）；用 `ThreadLocal` 标记实现非强制锁的同线程重入放行。
- 相关：依赖 `LockableStrategy` 与两个参数注解；reflection 包的 `ReflectionUtility` 负责策略实例化。

**LockableStrategy**
- 角色：锁策略接口。
- 职责：`getLock(Object... arguments)` 根据方法实参返回一把 `Lockable`。
- 相关：实现类 `ChainLockableStrategy`、`HashLockableStrategy`。

**ChainLockable**
- 角色：链锁。
- 职责：`instanceOf(Comparable...)` 为每个对象取实例锁并按 `CompareLock` 全序排序；排序后相邻相等的实例额外记入该类的类型锁，最终按"先类型锁、后实例锁"的顺序依次加锁/解锁。守护不变量：所有线程面对同一批对象时按相同顺序加锁。
- 相关：锁来源于 `CompareLockManager`（类型锁与实例锁）；由 `ChainLockableStrategy` 构造。

**ChainLockableStrategy**
- 角色：链锁策略。
- 职责：构造时扫描方法参数注解，记录"参数位置→锁参数还是锁元素"；`getLock` 收集被 `@LockableParameter` 标注的参数与被 `@LockableElement` 标注的数组/`Collection`/`Map` 值元素（跳过 null），组成链锁。
- 相关：元素收集规则与 `HashLockableStrategy` 完全一致。

**HashLockableStrategy**
- 角色：哈希锁策略。
- 职责：按与链锁相同的注解规则取参数（或元素），对其哈希值求和后对 1000 取模，返回预建数组中对应的 `HashLockable`。
- 相关：`HashLockable` 是 `ReentrantLock` 的简单包装。

**CompareLock**
- 角色：排序锁，`ReentrantLock` 的子类。
- 职责：持有对象类型与排序值，`compareTo` 先比类型名再比对象值；类 Javadoc 注明排序规则：不同类型的对象按 `Class` 排序，相同类型的对象按 `Comparable` 排序。
- 相关：由 `CompareLockManager` 创建与缓存。

**CompareLockManager**
- 角色：排序锁管理器，按 `Class` 维度全局单例。
- 职责：提供类型锁 `getClassLock()`；用 `WeakHashMap` 缓存实例锁 `getInstanceLock(Comparable)`，业务对象被回收后缓存随之失效。
- 相关：`ChainLockable.sortLocks` 的锁来源。

其余类一览：

| 类名 | 职责 |
| --- | --- |
| LockableParameter | 参数级注解，标注整个参数参与加锁。 |
| LockableElement | 参数级注解，标注锁参数内的元素（数组/Collection/Map 只锁值）。 |
| HashLockable | 哈希锁，包装一把 `ReentrantLock`。 |

## 3. 协作关系

以一次链锁调用为例：

1. 方法标注 `@LockableMethod(strategy = ChainLockableStrategy.class, value = true)`，参数标注 `@LockableParameter` 或 `@LockableElement`。
2. `LockableAspect.execute` 拦截调用，按 `Method` 取到（或首次构造）`ChainLockableStrategy` 实例。
3. `strategy.getLock(arguments)` 收集参数与元素得到 `ChainLockable`；构造过程中 `CompareLockManager` 为每个对象提供实例锁、为相邻相等的实例提供类型锁，`CompareLock` 完成全序排序。
4. 切面以 try-with-resources 调用 `lock.open()` → `point.proceed()` → `close()`，方法体在全部锁持有期间执行。

哈希锁路径的差别只在第 3 步：`HashLockableStrategy` 不排序，直接把参数哈希取模到 1000 把预建锁之一。

## 4. 设计决策

1. 链锁用"先类型锁、后实例锁、实例锁全局排序"的加锁顺序消除交叉加锁死锁。（依据：CompareLock.java 类 Javadoc 的排序顺序说明与 ChainLockable.sortLocks 实现。日期：未记录（2026-12-14 扫描确认仍生效）。）
2. 实例锁缓存使用弱引用，随业务对象生命周期回收。（依据：CompareLockManager.java 中 `instanceLocks` 的注释"实例锁(使用弱引用缓存)"。日期：未记录（2026-12-14 扫描确认仍生效）。）
3. 哈希锁以固定 1000 把锁分摊冲突，换取免排序的加锁开销。（依据：HashLockableStrategy.java 的 `size` 常量与 `getLock` 实现；理由：代码与笔记中未说明。日期：未记录（2026-12-14 扫描确认仍生效）。）
