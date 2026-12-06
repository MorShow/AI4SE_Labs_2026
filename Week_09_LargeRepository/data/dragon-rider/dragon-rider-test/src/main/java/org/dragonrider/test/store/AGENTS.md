<!-- Hierarchical repository guide. Keep paths and responsibilities aligned with the source. -->
# Agent guide: dragon-rider/dragon-rider-test/src/main/java/org/dragonrider/test/store

Reusable feature-store contract suite for CRUD, roles, groups, imports, and schema behavior.

Parent context: [../AGENTS.md](../AGENTS.md). Owning module: [dragon-rider-test](../../../../../../../AGENTS.md). Project overview: [architecture/build guide](../../../../../../../../AGENTS.md).

This is a leaf directory; there are no child directories in the inspected snapshot.

## Direct files

| File | Responsibility and useful details |
| --- | --- |
| [package-info.java](package-info.java) | Package declaration/documentation; no executable class is declared. |
| [RelicVaultTestSupport.java](RelicVaultTestSupport.java) | Published reusable JUnit contract suite. Declaration: `public abstract class RelicVaultTestSupport`. Methods: `initStore`, `enablePause`, `testStoreHasBeenInitialized`, `testReadAllFeatures`, `testReadNull`, `testReadEmpty`, `testReadNotExist`, `testReadFullFeature`, `testEnableNull`, `testEnableEmpty`. 86 distinct public/protected method names in total. |

## Change guidance

- Preserve the core persistence contract and representation shape for feature permissions, groups, strategies, and custom properties.
- Use existing adapter contract suites from dragon-rider-test. Inspect stub/null-return paths before relying on an operation.

## Related project types imported here

| Type | Local consumers |
| --- | --- |
| [DragonRider](../../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/DragonRider.java) | `RelicVaultTestSupport` |
| [Feature](../../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/core/Feature.java) | `RelicVaultTestSupport` |
| [RelicVault](../../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/core/RelicVault.java) | `RelicVaultTestSupport` |
| [ToggleDoctrine](../../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/core/ToggleDoctrine.java) | `RelicVaultTestSupport` |
| [FeatureAlreadyExistException](../../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/exception/FeatureAlreadyExistException.java) | `RelicVaultTestSupport` |
| [FeatureNotFoundException](../../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/exception/FeatureNotFoundException.java) | `RelicVaultTestSupport` |
| [GroupNotFoundException](../../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/exception/GroupNotFoundException.java) | `RelicVaultTestSupport` |
| [EstateScroll](../../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/property/EstateScroll.java) | `RelicVaultTestSupport` |
| [PropertyInt](../../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/property/PropertyInt.java) | `RelicVaultTestSupport` |
| [InMemoryRelicVault](../../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/store/InMemoryRelicVault.java) | `RelicVaultTestSupport` |
| [PonderationStrategy](../../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/strategy/PonderationStrategy.java) | `RelicVaultTestSupport` |
| [Util](../../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/utils/Util.java) | `RelicVaultTestSupport` |
| [AssertDragonRider](../AssertDragonRider.java) | `RelicVaultTestSupport` |

## Related test entry points

- [dragon-rider/dragon-rider-core/src/test/java/org/dragonrider/test/store/CoreRelicVaultTestSupport.java](../../../../../../../../dragon-rider-core/src/test/java/org/dragonrider/test/store/CoreRelicVaultTestSupport.java).
