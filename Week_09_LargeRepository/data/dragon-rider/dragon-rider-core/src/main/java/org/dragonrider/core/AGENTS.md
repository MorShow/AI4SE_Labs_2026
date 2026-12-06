<!-- Hierarchical repository guide. Keep paths and responsibilities aligned with the source. -->
# Agent guide: dragon-rider/dragon-rider-core/src/main/java/org/dragonrider/core

Feature domain model and extension contracts: RelicVault persistence, ToggleDoctrine evaluation, and ToggleContext execution data.

Parent context: [../AGENTS.md](../AGENTS.md). Owning module: [dragon-rider-core](../../../../../../AGENTS.md). Project overview: [architecture/build guide](../../../../../../../AGENTS.md).

This is a leaf directory; there are no child directories in the inspected snapshot.

## Direct files

| File | Responsibility and useful details |
| --- | --- |
| [Feature.java](Feature.java) | Feature flag state, identifier, permissions, group, custom properties, and optional ToggleDoctrine. Methods: `toJson`, `fromJson`, `enable`, `disable`, `toggle`, `addProperty`. 22 distinct public/protected method names in total. Empty or null-only bodies include `fromJson`; inspect whether they are intentional no-ops or unfinished operations. |
| [package-info.java](package-info.java) | Package declaration/documentation; no executable class is declared. |
| [RelicVault.java](RelicVault.java) | Feature persistence contract covering CRUD, permissions, groups, imports, and schema creation. |
| [ToggleContext.java](ToggleContext.java) | Typed execution-context key/value container passed to strategy evaluation. Methods: `containsKey`, `addValue`, `putString`, `putBoolean`, `putDate`, `putInt`, `putDouble`. 16 distinct public/protected method names in total. |
| [ToggleDoctrine.java](ToggleDoctrine.java) | Strategy extension contract: initialize parameters and evaluate a feature against a store and execution context. |

## Change guidance

- These contracts are implemented across many storage modules. Keep feature CRUD, role/group behavior, strategy parameters, and context semantics consistent with shared adapter tests.

## Related project types imported here

| Type | Local consumers |
| --- | --- |
| [PropertyNotFoundException](../exception/PropertyNotFoundException.java) | `Feature` |
| [Property](../property/Property.java) | `Feature` |
| [PropertyFactory](../property/util/PropertyFactory.java) | `Feature` |
| [JsonUtils](../utils/JsonUtils.java) | `Feature` |
| [MappingUtil](../utils/MappingUtil.java) | `Feature` |
| [Util](../utils/Util.java) | `Feature` |

## Related test entry points

- [dragon-rider/dragon-rider-core/src/test/java/org/dragonrider/lab/PropertyFeature.java](../../../../../test/java/org/dragonrider/lab/PropertyFeature.java).
- [dragon-rider/dragon-rider-core/src/test/java/org/dragonrider/lab/RelicVaultOverPropertyStore.java](../../../../../test/java/org/dragonrider/lab/RelicVaultOverPropertyStore.java).
- [dragon-rider/dragon-rider-core/src/test/java/org/dragonrider/test/FeatureTest.java](../../../../../test/java/org/dragonrider/test/FeatureTest.java).
- [dragon-rider/dragon-rider-core/src/test/java/org/dragonrider/test/audit/RelicVaultAuditProxyTest.java](../../../../../test/java/org/dragonrider/test/audit/RelicVaultAuditProxyTest.java).
- [dragon-rider/dragon-rider-core/src/test/java/org/dragonrider/test/parser/FeatureXmlParserTest.java](../../../../../test/java/org/dragonrider/test/parser/FeatureXmlParserTest.java).
- [dragon-rider/dragon-rider-core/src/test/java/org/dragonrider/test/store/CoreRelicVaultTestSupport.java](../../../../../test/java/org/dragonrider/test/store/CoreRelicVaultTestSupport.java).
- [dragon-rider/dragon-rider-core/src/test/java/org/dragonrider/test/store/InMemoryRelicVaultTest.java](../../../../../test/java/org/dragonrider/test/store/InMemoryRelicVaultTest.java).
- [dragon-rider/dragon-rider-core/src/test/java/org/dragonrider/test/store/JdbcFeatureDataSourceTest.java](../../../../../test/java/org/dragonrider/test/store/JdbcFeatureDataSourceTest.java).

Further tests reference these types; search the source names and inspect inherited contract suites for complete coverage.
