<!-- Hierarchical repository guide. Keep paths and responsibilities aligned with the source. -->
# Agent guide: dragon-rider/dragon-rider-store-rune-coffer/src/main/java/org/dragonrider/store

Persistence adapter implementations for this module. JSR-107/JCache cache-manager abstraction and feature/property stores reused by the Ignite and Hazelcast integrations.

Parent context: [../AGENTS.md](../AGENTS.md). Owning module: [dragon-rider-store-rune-coffer](../../../../../../AGENTS.md). Project overview: [architecture/build guide](../../../../../../../AGENTS.md).

This is a leaf directory; there are no child directories in the inspected snapshot.

## Direct files

| File | Responsibility and useful details |
| --- | --- |
| [package-info.java](package-info.java) | Package declaration/documentation; no executable class is declared. |
| [PropertyStoreRuneCoffer.java](PropertyStoreRuneCoffer.java) | Property persistence adapter. Declaration: `public class PropertyStoreRuneCoffer extends AbstractPropertyStore`. Methods: `existProperty`, `createProperty`, `readProperty`, `updateProperty`, `deleteProperty`, `readAllProperties`, `listPropertyNames`, `clear`. 10 distinct public/protected method names in total. |
| [RelicVaultRuneCoffer.java](RelicVaultRuneCoffer.java) | Feature persistence adapter/support. Declaration: `public class RelicVaultRuneCoffer extends AbstractRelicVault`. Methods: `exist`, `read`, `update`, `enable`, `disable`, `create`, `readAll`, `delete`, `grantRoleOnFeature`, `removeRoleFromFeature`. 20 distinct public/protected method names in total. |

## Change guidance

- Preserve the core persistence contract and representation shape for feature permissions, groups, strategies, and custom properties.
- Use existing adapter contract suites from dragon-rider-test. Inspect stub/null-return paths before relying on an operation.

## Related project types imported here

| Type | Local consumers |
| --- | --- |
| [Feature](../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/core/Feature.java) | `RelicVaultRuneCoffer` |
| [RelicVault](../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/core/RelicVault.java) | `RelicVaultRuneCoffer` |
| [FeatureAlreadyExistException](../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/exception/FeatureAlreadyExistException.java) | `RelicVaultRuneCoffer` |
| [FeatureNotFoundException](../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/exception/FeatureNotFoundException.java) | `RelicVaultRuneCoffer` |
| [GroupNotFoundException](../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/exception/GroupNotFoundException.java) | `RelicVaultRuneCoffer` |
| [PropertyAlreadyExistException](../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/exception/PropertyAlreadyExistException.java) | `PropertyStoreRuneCoffer` |
| [PropertyNotFoundException](../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/exception/PropertyNotFoundException.java) | `PropertyStoreRuneCoffer` |
| [Property](../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/property/Property.java) | `PropertyStoreRuneCoffer` |
| [AbstractPropertyStore](../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/property/store/AbstractPropertyStore.java) | `PropertyStoreRuneCoffer` |
| [PropertyStore](../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/property/store/PropertyStore.java) | `PropertyStoreRuneCoffer` |
| [Util](../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/utils/Util.java) | `PropertyStoreRuneCoffer`, `RelicVaultRuneCoffer` |
| [DragonRiderRuneCofferManager](../cache/DragonRiderRuneCofferManager.java) | `PropertyStoreRuneCoffer`, `RelicVaultRuneCoffer` |

## Related test entry points

- [dragon-rider/dragon-rider-store-rune-coffer/src/test/java/org/dragonrider/cache/store/RelicVaultRuneCofferTest.java](../../../../../test/java/org/dragonrider/cache/store/RelicVaultRuneCofferTest.java).
- [dragon-rider/dragon-rider-store-rune-coffer/src/test/java/org/dragonrider/cache/store/RelicVaultRuneCofferTestRICache.java](../../../../../test/java/org/dragonrider/cache/store/RelicVaultRuneCofferTestRICache.java).
- [dragon-rider/dragon-rider-store-rune-coffer/src/test/java/org/dragonrider/propertystore/PropertyStoreRuneCofferTest.java](../../../../../test/java/org/dragonrider/propertystore/PropertyStoreRuneCofferTest.java).
- [dragon-rider/dragon-rider-store-rune-coffer/src/test/java/org/dragonrider/propertystore/PropertyStoreRuneCofferTestRICache.java](../../../../../test/java/org/dragonrider/propertystore/PropertyStoreRuneCofferTestRICache.java).
