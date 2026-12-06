<!-- Hierarchical repository guide. Keep paths and responsibilities aligned with the source. -->
# Agent guide: dragon-rider/dragon-rider-test/src/main/java/org/dragonrider/test

Shared assertions and constants for the standard adapter-test dataset.

Parent context: [../AGENTS.md](../AGENTS.md). Owning module: [dragon-rider-test](../../../../../../AGENTS.md). Project overview: [architecture/build guide](../../../../../../../AGENTS.md).

## Immediate subdirectories

| Child guide | Responsibility | Original files below |
| --- | --- | ---: |
| [audit/](audit/AGENTS.md) | Reusable audit repository contract tests for writes, searches, statistics, charts, and purges. | 1 |
| [cache/](cache/AGENTS.md) | Reusable JUnit cache-manager contract suite. | 2 |
| [propertystore/](propertystore/AGENTS.md) | Reusable property-store contract suite for validation, CRUD, fixed values, imports, and clearing. | 2 |
| [security/](security/AGENTS.md) | Configurable authorization-manager test double. | 2 |
| [store/](store/AGENTS.md) | Reusable feature-store contract suite for CRUD, roles, groups, imports, and schema behavior. | 2 |

## Direct files

| File | Responsibility and useful details |
| --- | --- |
| [AssertDragonRider.java](AssertDragonRider.java) | Published assertions for feature existence/evaluation, properties, and permissions. Methods: `assertThatFeatureExist`, `assertThatPropertyExist`, `assertThatFeatureDoesNotExist`, `assertThatPropertyDoesNotExist`, `assertThatFeatureFlipped`, `assertThatFeatureNotFlipped`, `assertThatCurrentUserIsAllowedOnFeature`, `assertThatCurrentUserIsNotAllowedOnFeature`, `assertThatStoreHasSize`, `assertThatPropertyStoreHasSize`. 28 distinct public/protected method names in total. |
| [package-info.java](package-info.java) | Package declaration/documentation; no executable class is declared. |
| [TestsDragonRiderConstants.java](TestsDragonRiderConstants.java) | Shared names, keys, schema fields, or configuration constants for this integration. |

## Change guidance

- Follow the existing module extension contracts and reuse its helpers/configuration. Related project types imported here are linked below.

## Related project types imported here

| Type | Local consumers |
| --- | --- |
| [DragonRider](../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/DragonRider.java) | `AssertDragonRider` |
| [Property](../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/property/Property.java) | `AssertDragonRider` |

## Related test entry points

- [dragon-rider/dragon-rider-core/src/test/java/org/dragonrider/test/AssertDragonRider.java](../../../../../../../dragon-rider-core/src/test/java/org/dragonrider/test/AssertDragonRider.java).
