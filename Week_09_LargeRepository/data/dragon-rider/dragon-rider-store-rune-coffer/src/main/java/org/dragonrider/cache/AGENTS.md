<!-- Hierarchical repository guide. Keep paths and responsibilities aligned with the source. -->
# Agent guide: dragon-rider/dragon-rider-store-rune-coffer/src/main/java/org/dragonrider/cache

Feature/property cache-provider integration. JSR-107/JCache cache-manager abstraction and feature/property stores reused by the Ignite and Hazelcast integrations.

Parent context: [../AGENTS.md](../AGENTS.md). Owning module: [dragon-rider-store-rune-coffer](../../../../../../AGENTS.md). Project overview: [architecture/build guide](../../../../../../../AGENTS.md).

This is a leaf directory; there are no child directories in the inspected snapshot.

## Direct files

| File | Responsibility and useful details |
| --- | --- |
| [DragonRiderRuneCofferManager.java](DragonRiderRuneCofferManager.java) | JCache-based implementation of the common feature/property cache-manager contract. Methods: `createCacheForFeatures`, `createCacheForProperties`, `listCachedFeatureNames`, `clearFeatures`, `clearProperties`, `evictFeature`, `evictProperty`, `putFeature`, `putProperty`, `listCachedPropertyNames`. 25 distinct public/protected method names in total. Empty or null-only bodies include `catch`; inspect whether they are intentional no-ops or unfinished operations. |
| [package-info.java](package-info.java) | Package declaration/documentation; no executable class is declared. |

## Change guidance

- Check TTL, invalidation, and target-store delegation together. Local memory caches need explicit coordination when stores change in another process.

## Related project types imported here

| Type | Local consumers |
| --- | --- |
| [Feature](../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/core/Feature.java) | `DragonRiderRuneCofferManager` |
| [Property](../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/property/Property.java) | `DragonRiderRuneCofferManager` |
