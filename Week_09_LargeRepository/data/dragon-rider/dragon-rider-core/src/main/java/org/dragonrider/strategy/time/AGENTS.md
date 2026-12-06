<!-- Hierarchical repository guide. Keep paths and responsibilities aligned with the source. -->
# Agent guide: dragon-rider/dragon-rider-core/src/main/java/org/dragonrider/strategy/time

Release-date and office-hour strategies with hour interval representation.

Parent context: [../AGENTS.md](../AGENTS.md). Owning module: [dragon-rider-core](../../../../../../../AGENTS.md). Project overview: [architecture/build guide](../../../../../../../../AGENTS.md).

This is a leaf directory; there are no child directories in the inspected snapshot.

## Direct files

| File | Responsibility and useful details |
| --- | --- |
| [HourInterval.java](HourInterval.java) | Office-hour interval representation and boundary handling. Methods: `init`, `matches`. 6 distinct public/protected method names in total. |
| [OfficeHourStrategy.java](OfficeHourStrategy.java) | Evaluates configured weekday/hour intervals. Methods: `init`, `parseIntervalsExpression`, `matches`, `evaluate`. |
| [package-info.java](package-info.java) | Package declaration/documentation; no executable class is declared. |
| [ReleaseDateFlipStrategy.java](ReleaseDateFlipStrategy.java) | Enables evaluation after a configured release date. Methods: `init`, `evaluate`. 3 distinct public/protected method names in total. |

## Change guidance

- Keep init-parameter names and evaluate behavior aligned with XML configuration and strategy tests. RevolvingDoctrine is the shared base class.

## Related project types imported here

| Type | Local consumers |
| --- | --- |
| [RelicVault](../../core/RelicVault.java) | `OfficeHourStrategy`, `ReleaseDateFlipStrategy` |
| [ToggleContext](../../core/ToggleContext.java) | `OfficeHourStrategy`, `ReleaseDateFlipStrategy` |
| [RevolvingDoctrine](../RevolvingDoctrine.java) | `OfficeHourStrategy`, `ReleaseDateFlipStrategy` |
| [Util](../../utils/Util.java) | `HourInterval` |

## Related test entry points

- [dragon-rider/dragon-rider-core/src/test/java/org/dragonrider/test/strategy/OfficeHourStrategyTest.java](../../../../../../test/java/org/dragonrider/test/strategy/OfficeHourStrategyTest.java).
- [dragon-rider/dragon-rider-core/src/test/java/org/dragonrider/test/strategy/ReleaseDateFlipStrategyTest.java](../../../../../../test/java/org/dragonrider/test/strategy/ReleaseDateFlipStrategyTest.java).
