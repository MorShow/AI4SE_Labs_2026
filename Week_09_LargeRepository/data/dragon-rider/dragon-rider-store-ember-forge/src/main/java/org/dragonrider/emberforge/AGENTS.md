<!-- Hierarchical repository guide. Keep paths and responsibilities aligned with the source. -->
# Agent guide: dragon-rider/dragon-rider-store-ember-forge/src/main/java/org/dragonrider/emberforge

Backend connection, constants, mapping, or integration types. Apache Ignite dependency integration through JCache-compatible provider/manager wrappers and feature/property stores.

Parent context: [../AGENTS.md](../AGENTS.md). Owning module: [dragon-rider-store-ember-forge](../../../../../../AGENTS.md). Project overview: [architecture/build guide](../../../../../../../AGENTS.md).

## Immediate subdirectories

| Child guide | Responsibility | Original files below |
| --- | --- | ---: |
| [runecoffer/](runecoffer/AGENTS.md) | JCache CachingProvider and CacheManager wrappers around the Ignite dependency integration. | 2 |
| [store/](store/AGENTS.md) | Persistence adapter implementations for this module. Apache Ignite dependency integration through JCache-compatible provider/manager wrappers and feature/property stores. | 2 |

## Direct files

| File | Responsibility and useful details |
| --- | --- |
| [DragonRiderCacheManagerEmberForge.java](DragonRiderCacheManagerEmberForge.java) | Connects the shared JCache manager abstraction to the Ignite dependency integration. Methods: `initCachingProvider`. 3 distinct public/protected method names in total. |

## Change guidance

- Follow the existing module extension contracts and reuse its helpers/configuration. Related project types imported here are linked below.

## Related project types imported here

| Type | Local consumers |
| --- | --- |
| [EmberForgeCachingProviderImpl](runecoffer/EmberForgeCachingProviderImpl.java) | `DragonRiderCacheManagerEmberForge` |
| [DragonRiderRuneCofferManager](../../../../../../../dragon-rider-store-rune-coffer/src/main/java/org/dragonrider/cache/DragonRiderRuneCofferManager.java) | `DragonRiderCacheManagerEmberForge` |
