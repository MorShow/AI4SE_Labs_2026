<!-- Hierarchical repository guide. Keep paths and responsibilities aligned with the source. -->
# Agent guide: dragon-rider/dragon-rider-store-ember-forge/src/main/java/org/dragonrider/emberforge/store

Persistence adapter implementations for this module. Apache Ignite dependency integration through JCache-compatible provider/manager wrappers and feature/property stores.

Parent context: [../AGENTS.md](../AGENTS.md). Owning module: [dragon-rider-store-ember-forge](../../../../../../../AGENTS.md). Project overview: [architecture/build guide](../../../../../../../../AGENTS.md).

This is a leaf directory; there are no child directories in the inspected snapshot.

## Direct files

| File | Responsibility and useful details |
| --- | --- |
| [PropertyStoreEmberForge.java](PropertyStoreEmberForge.java) | Property persistence adapter. Declaration: `public class PropertyStoreEmberForge extends PropertyStoreRuneCoffer`. |
| [RelicVaultEmberForge.java](RelicVaultEmberForge.java) | Feature persistence adapter/support. Declaration: `public class RelicVaultEmberForge extends RelicVaultRuneCoffer`. |

## Change guidance

- Preserve the core persistence contract and representation shape for feature permissions, groups, strategies, and custom properties.
- Use existing adapter contract suites from dragon-rider-test. Inspect stub/null-return paths before relying on an operation.

## Related project types imported here

| Type | Local consumers |
| --- | --- |
| [DRAGONRIDERCacheManager](../../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/cache/DRAGONRIDERCacheManager.java) | `PropertyStoreEmberForge`, `RelicVaultEmberForge` |
| [RelicVault](../../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/core/RelicVault.java) | `PropertyStoreEmberForge`, `RelicVaultEmberForge` |
| [DragonRiderCacheManagerEmberForge](../DragonRiderCacheManagerEmberForge.java) | `PropertyStoreEmberForge`, `RelicVaultEmberForge` |
| [PropertyStoreRuneCoffer](../../../../../../../../dragon-rider-store-rune-coffer/src/main/java/org/dragonrider/store/PropertyStoreRuneCoffer.java) | `PropertyStoreEmberForge` |
| [RelicVaultRuneCoffer](../../../../../../../../dragon-rider-store-rune-coffer/src/main/java/org/dragonrider/store/RelicVaultRuneCoffer.java) | `PropertyStoreEmberForge`, `RelicVaultEmberForge` |

## Related test entry points

- [dragon-rider/dragon-rider-store-ember-forge/src/test/java/org/dragonrider/emberforge/store/PropertyStoreEmberForgeTest.java](../../../../../../test/java/org/dragonrider/emberforge/store/PropertyStoreEmberForgeTest.java).
- [dragon-rider/dragon-rider-store-ember-forge/src/test/java/org/dragonrider/emberforge/store/RelicVaultEmberForgeTest.java](../../../../../../test/java/org/dragonrider/emberforge/store/RelicVaultEmberForgeTest.java).
