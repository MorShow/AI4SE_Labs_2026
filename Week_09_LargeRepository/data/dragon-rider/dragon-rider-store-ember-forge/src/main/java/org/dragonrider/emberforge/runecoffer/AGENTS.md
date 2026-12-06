<!-- Hierarchical repository guide. Keep paths and responsibilities aligned with the source. -->
# Agent guide: dragon-rider/dragon-rider-store-ember-forge/src/main/java/org/dragonrider/emberforge/runecoffer

JCache CachingProvider and CacheManager wrappers around the Ignite dependency integration.

Parent context: [../AGENTS.md](../AGENTS.md). Owning module: [dragon-rider-store-ember-forge](../../../../../../../AGENTS.md). Project overview: [architecture/build guide](../../../../../../../../AGENTS.md).

This is a leaf directory; there are no child directories in the inspected snapshot.

## Direct files

| File | Responsibility and useful details |
| --- | --- |
| [EmberForgeCachingManagerImpl.java](EmberForgeCachingManagerImpl.java) | JCache CacheManager wrapper over the backend cache instance. Methods: `createCache`, `destroyCache`, `enableManagement`, `enableStatistics`, `close`, `unwrap`. 13 distinct public/protected method names in total. |
| [EmberForgeCachingProviderImpl.java](EmberForgeCachingProviderImpl.java) | JCache CachingProvider implementation supplying the backend cache manager wrapper. Methods: `close`. 7 distinct public/protected method names in total. Empty or null-only bodies include `catch`; inspect whether they are intentional no-ops or unfinished operations. |

## Change guidance

- Follow the existing module extension contracts and reuse its helpers/configuration. Related project types imported here are linked below.

## Related project types imported here

| Type | Local consumers |
| --- | --- |
| [DragonRiderRuneCofferManager](../../../../../../../../dragon-rider-store-rune-coffer/src/main/java/org/dragonrider/cache/DragonRiderRuneCofferManager.java) | `EmberForgeCachingManagerImpl` |
