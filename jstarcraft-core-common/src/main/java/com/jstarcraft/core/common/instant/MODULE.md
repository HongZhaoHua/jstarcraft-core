# com.jstarcraft.core.common.instant 契约（MODULE.md）

> 动这个模块之前阅读。只写长期稳定的内容：核心接口、核心类的职责与关系，仍然生效的设计决策。未处置的问题放同目录的 ISSUES.md。
> 所在子项目的整体定位与依赖见 [PROJECT.md](../../../../../../../../PROJECT.md)。

## 1. 定位与边界

本模块负责历法日期与日期时间表达式：以 `CalendarDate` 抽象阳历、太阴历、阴阳历（中国农历）三种历法日期，并在它们与 `java.time.LocalDate` 之间互转；以 `DateTimeExpression` 及其子类解析空格分隔的表达式字符串，计算任意时刻的上一次/下一次触发时间并判断匹配。二十四节气（`TermType`）与十二星座（`ZodiacType`）的计算也在本模块。本模块只计算触发时间点，不负责定时任务的调度执行。

## 2. 核心接口与核心类

**CalendarDate**
- 角色：三种历法日期的统一接口。
- 职责：暴露历法类型、年、月、日、是否闰（闰年或闰月）以及对应的 `LocalDate`；按 `getDate()` 实现比较。守护不变量：任一历法日期都能换算为 `LocalDate`。
- 相关：`SolarDate`、`LunarDate`、`LunisolarDate` 的公共父接口；`CalendarType` 的工厂产物。

**CalendarType**
- 角色：历法类型枚举（Solar、Lunar、Lunisolar）。
- 职责：持有每种历法的转换器 `Function<LocalDate, CalendarDate>` 与最小/最大日期；`getCalendarDate(LocalDate)` 是从标准日期进入各历法的入口。
- 相关：引用三个日期实现类的构造器引用；日期边界取自各实现类的 `MINIMUM_YEAR`/`MAXIMUM_YEAR`。

**LunisolarDate**
- 角色：阴阳历（中国农历）日期，本模块唯一自行实现历法规则的类。
- 职责：内置 1850-2149 年逐年数据表 `lunar2Solar`（每行含该年闰月月份与各月初一的公历日期），用二分查找完成公历↔农历双向换算；静态方法提供闰年表、闰月与月天数查询。守护不变量：年份必须落在数据表范围内。
- 相关：被 `CalendarType.Lunisolar` 与 `LunisolarExpression` 使用。

**DateTimeExpression**
- 角色：所有日期时间表达式的抽象基类。
- 职责：定义 `getPreviousDateTime`/`getNextDateTime`/`isMatchDateTime` 三个抽象操作，并为 `LocalDateTime`/`Instant` 提供按 UTC 换算的重载。
- 相关：六个子类 `SolarExpression`、`LunarExpression`、`LunisolarExpression`、`TermExpression`、`IntervalExpression`、`CronExpression`。

**SolarExpression**
- 角色：阳历表达式，Quartz 风格 Cron 变体的自研实现。
- 职责：解析 6 或 7 个字段（秒 分 时 日 月 周 [年]）为按月天数区分的四张日位图和秒/分/时/月/年位图与周集合，支持 `*`、`,`、`-`、`/`、`?`、`L`、`W`、`#`；按位图逐日推进计算前/后触发点。年份范围 1850-2150。
- 相关：`LunarExpression`/`LunisolarExpression` 与它结构同构，日位图改为大月/小月两张，换算走对应历法。

**TermExpression**
- 角色：节气表达式。
- 职责：解析 4 或 5 个字段（秒 分 时 节气 [年]），节气字段可直接写 `TermType` 枚举名；触发点计算依赖 `TermType.getDate(int)` 得到每年各节气的公历日期。年份范围 1900-2100。
- 相关：与 `TermType` 协作。

**CronExpression**
- 角色：标准 Cron 表达式实现。
- 职责：基于 cron-utils 定义秒/分/时/日/月/周/可选年字段，解析与触发点计算委托 `ExecutionTime`；日与周互斥由 `CronConstraintsFactory` 校验。
- 相关：`DateTimeExpression` 子类中唯一不自研匹配算法的实现。

其余类一览：

| 类名 | 职责 |
| --- | --- |
| SolarDate | 阳历日期，直接包装 `LocalDate`，月份超 12 时向年份进位。 |
| LunarDate | 太阴历（伊斯兰历）日期，包装 JDK `HijrahDate`，支持 1300-1600 年。 |
| LunarExpression | 太阴历表达式，结构同 `SolarExpression`，日字段支持 `L` 前缀表示倒数第几天。 |
| LunisolarExpression | 阴阳历表达式，结构同 `LunarExpression`，年份范围取自 `LunisolarDate`。 |
| IntervalExpression | 间隔表达式，解析"参考时间(6 字段)+间隔秒数"共 7 个字段，按参考时间加固定秒数间隔取触发点。 |
| TermType | 二十四节气枚举，用公式 `[Y*D+C]-L`（类 Javadoc 注明）加特殊年份修正表计算指定年份的节气日期。 |
| ZodiacType | 十二星座枚举，按月日区间判定星座，入口为 `getZodiac(...)` 系列静态方法。 |
| MoonPhase | 月相占位类，当前无任何成员。 |

## 3. 协作关系

以"计算农历表达式下一次触发时间"为例：

1. 使用方构造 `new LunisolarExpression("0 0 8 1 1")`，构造器把各字段解析成位图（大月日、小月日、月、年）。
2. 调用 `getNextDateTime(ZonedDateTime)`，实现按秒/分/时位图推进时刻，再按月/日/年位图推进日期。
3. 日期推进过程中经 `LunisolarDate` 在公历与农历之间换算：`LocalDate` 走构造器查表得到农历年月日，农历年月日走 `getDate()` 查表还原公历，据此判断某个农历日是否命中位图。
4. 命中后返回触发时刻；`isMatchDateTime` 用同一套位图做判断。

`CalendarType.getCalendarDate(LocalDate)` 是独立于表达式的换算入口，供只需要"公历→某历法日期"的调用方使用。

## 4. 设计决策

1. 太阴历与阴阳历分开实现：`LunarDate` 复用 JDK 内置 `HijrahDate`（伊斯兰历），中国农历由 `LunisolarDate` 查表实现。（依据：LunarDate.java 使用 `java.time.chrono.HijrahDate`，CalendarType.java 类注释列出三种历法划分；理由：代码与笔记中未说明。日期：未记录（2026-12-14 扫描确认仍生效）。）
2. 农历换算采用 1850-2149 年逐年数据表加二分查找，不做算法推算。（依据：LunisolarDate.java 的 `lunar2Solar` 表与 `binarySearch`；calendar.txt 收录香港天文台公历农历对照表等资料来源。日期：未记录（2026-12-14 扫描确认仍生效）。）
3. 节气日期用经验公式 `[Y*D+C]-L` 计算并对特殊年份按修正表偏移。（依据：TermType.java 类 Javadoc 与 `table` 字段；calendar.txt 收录"20世纪至22世纪二十四节气的计算公式"来源。日期：未记录（2026-12-14 扫描确认仍生效）。）
4. 阳历/阴历/阴阳历/节气四种表达式自研位图匹配，标准 Cron 场景复用 cron-utils。（依据：SolarExpression.java 等四个类的 `BitSet` 字段与 CronExpression.java 的 `CronParser`；理由：代码与笔记中未说明。日期：未记录（2026-12-14 扫描确认仍生效）。）
