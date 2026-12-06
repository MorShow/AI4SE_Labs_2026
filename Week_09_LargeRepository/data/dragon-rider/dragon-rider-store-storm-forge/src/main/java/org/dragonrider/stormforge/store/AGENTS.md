<!-- Hierarchical repository guide. Keep paths and responsibilities aligned with the source. -->
# Agent guide: dragon-rider/dragon-rider-store-storm-forge/src/main/java/org/dragonrider/stormforge/store

Persistence adapter implementations for this module. Hazelcast cache manager and feature/property stores built on the JCache module.

Parent context: [../AGENTS.md](../AGENTS.md). Owning module: [dragon-rider-store-storm-forge](../../../../../../../AGENTS.md). Project overview: [architecture/build guide](../../../../../../../../AGENTS.md).

This is a leaf directory; there are no child directories in the inspected snapshot.

## Direct files

| File | Responsibility and useful details |
| --- | --- |
| [PropertyStoreStormForge.java](PropertyStoreStormForge.java) | Property persistence adapter. Declaration: `public class PropertyStoreStormForge extends PropertyStoreRuneCoffer`. |
| [RelicVaultStormForge.java](RelicVaultStormForge.java) | Feature persistence adapter/support. Declaration: `public class RelicVaultStormForge extends RelicVaultRuneCoffer`. |

## Change guidance

- Preserve the core persistence contract and representation shape for feature permissions, groups, strategies, and custom properties.
- Use existing adapter contract suites from dragon-rider-test. Inspect stub/null-return paths before relying on an operation.

## Related project types imported here

| Type | Local consumers |
| --- | --- |
| [DRAGONRIDERCacheManager](../../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/cache/DRAGONRIDERCacheManager.java) | `PropertyStoreStormForge`, `RelicVaultStormForge` |
| [RelicVault](../../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/core/RelicVault.java) | `PropertyStoreStormForge`, `RelicVaultStormForge` |
| [PropertyStoreRuneCoffer](../../../../../../../../dragon-rider-store-rune-coffer/src/main/java/org/dragonrider/store/PropertyStoreRuneCoffer.java) | `PropertyStoreStormForge` |
| [RelicVaultRuneCoffer](../../../../../../../../dragon-rider-store-rune-coffer/src/main/java/org/dragonrider/store/RelicVaultRuneCoffer.java) | `PropertyStoreStormForge`, `RelicVaultStormForge` |
| [CacheManagerStormForge](../CacheManagerStormForge.java) | `PropertyStoreStormForge`, `RelicVaultStormForge` |

## Related test entry points

- [dragon-rider/dragon-rider-store-storm-forge/src/test/java/org/dragonrider/stormforge/store/PropertyStoreStormForgeTest.java](../../../../../../test/java/org/dragonrider/stormforge/store/PropertyStoreStormForgeTest.java).
- [dragon-rider/dragon-rider-store-storm-forge/src/test/java/org/dragonrider/stormforge/store/RelicVaultStormForgeTest.java](../../../../../../test/java/org/dragonrider/stormforge/store/RelicVaultStormForgeTest.java).
