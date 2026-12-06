<!-- Hierarchical repository guide. Keep paths and responsibilities aligned with the source. -->
# Agent guide: dragon-rider/dragon-rider-store-storm-forge/src/main/java/org/dragonrider/stormforge

Backend connection, constants, mapping, or integration types. Hazelcast cache manager and feature/property stores built on the JCache module.

Parent context: [../AGENTS.md](../AGENTS.md). Owning module: [dragon-rider-store-storm-forge](../../../../../../AGENTS.md). Project overview: [architecture/build guide](../../../../../../../AGENTS.md).

## Immediate subdirectories

| Child guide | Responsibility | Original files below |
| --- | --- | ---: |
| [store/](store/AGENTS.md) | Persistence adapter implementations for this module. Hazelcast cache manager and feature/property stores built on the JCache module. | 2 |

## Direct files

| File | Responsibility and useful details |
| --- | --- |
| [CacheManagerStormForge.java](CacheManagerStormForge.java) | Hazelcast configuration/provider integration for the shared JCache manager. Methods: `initCachingProvider`. 3 distinct public/protected method names in total. |

## Change guidance

- Follow the existing module extension contracts and reuse its helpers/configuration. Related project types imported here are linked below.

## Related project types imported here

| Type | Local consumers |
| --- | --- |
| [DragonRiderRuneCofferManager](../../../../../../../dragon-rider-store-rune-coffer/src/main/java/org/dragonrider/cache/DragonRiderRuneCofferManager.java) | `CacheManagerStormForge` |

## Related test entry points

- [dragon-rider/dragon-rider-store-storm-forge/src/test/java/org/dragonrider/stormforge/CacheManagerStormForgeTest.java](../../../../../test/java/org/dragonrider/stormforge/CacheManagerStormForgeTest.java).
