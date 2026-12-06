<!-- Hierarchical repository guide. Keep paths and responsibilities aligned with the source. -->
# Agent guide: dragon-rider/dragon-rider-core/src/main/java/org/dragonrider/strategy

Built-in client/server filtering, allow/deny lists, weighted selection, dark launch, and the shared RevolvingDoctrine strategy base class.

Parent context: [../AGENTS.md](../AGENTS.md). Owning module: [dragon-rider-core](../../../../../../AGENTS.md). Project overview: [architecture/build guide](../../../../../../../AGENTS.md).

## Immediate subdirectories

| Child guide | Responsibility | Original files below |
| --- | --- | ---: |
| [el/](el/AGENTS.md) | Boolean feature-expression strategy, expression tree nodes/operators, and parsing. | 5 |
| [time/](time/AGENTS.md) | Release-date and office-hour strategies with hour interval representation. | 4 |

## Direct files

| File | Responsibility and useful details |
| --- | --- |
| [BlackListStrategy.java](BlackListStrategy.java) | Denies feature access to configured client identifiers. Methods: `evaluate`. |
| [ClientFilterStrategy.java](ClientFilterStrategy.java) | Common client-name filter strategy support. Methods: `init`, `evaluate`. |
| [DarkLaunchStrategy.java](DarkLaunchStrategy.java) | Samples a subset of requests for dark-launch feature behavior. |
| [package-info.java](package-info.java) | Package declaration/documentation; no executable class is declared. |
| [PonderationStrategy.java](PonderationStrategy.java) | Weighted/probabilistic feature-selection strategy; inspect evaluate rather than its stale release-date class comment. Methods: `init`, `evaluate`. 4 distinct public/protected method names in total. |
| [RevolvingDoctrine.java](RevolvingDoctrine.java) | Abstract strategy base providing initialization parameters, required-parameter checks, and serialization. Methods: `init`, `assertRequiredParameter`, `toJson`. 6 distinct public/protected method names in total. |
| [ServerFilterStrategy.java](ServerFilterStrategy.java) | Evaluates a feature against configured server host names. Methods: `init`, `evaluate`. |
| [WhiteListStrategy.java](WhiteListStrategy.java) | Allows feature access to configured client identifiers. |

## Change guidance

- Keep init-parameter names and evaluate behavior aligned with XML configuration and strategy tests. RevolvingDoctrine is the shared base class.

## Related project types imported here

| Type | Local consumers |
| --- | --- |
| [RelicVault](../core/RelicVault.java) | `BlackListStrategy`, `ClientFilterStrategy`, `PonderationStrategy`, `ServerFilterStrategy` |
| [ToggleContext](../core/ToggleContext.java) | `BlackListStrategy`, `ClientFilterStrategy`, `PonderationStrategy`, `ServerFilterStrategy` |
| [ToggleDoctrine](../core/ToggleDoctrine.java) | `RevolvingDoctrine` |
| [IOUtil](../utils/IOUtil.java) | `ServerFilterStrategy` |
| [JsonUtils](../utils/JsonUtils.java) | `RevolvingDoctrine` |
| [MappingUtil](../utils/MappingUtil.java) | `RevolvingDoctrine` |

## Related test entry points

- [dragon-rider/dragon-rider-core/src/test/java/org/dragonrider/test/strategy/ClientFilterStrategyTest.java](../../../../../test/java/org/dragonrider/test/strategy/ClientFilterStrategyTest.java).
- [dragon-rider/dragon-rider-core/src/test/java/org/dragonrider/test/strategy/PonderationStrategyTest.java](../../../../../test/java/org/dragonrider/test/strategy/PonderationStrategyTest.java).
- [dragon-rider/dragon-rider-core/src/test/java/org/dragonrider/test/strategy/ServerFilterStrategyTest.java](../../../../../test/java/org/dragonrider/test/strategy/ServerFilterStrategyTest.java).
