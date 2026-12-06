<!-- Hierarchical repository guide. Keep paths and responsibilities aligned with the source. -->
# Agent guide: dragon-rider/dragon-rider-core/src/main/java/org/dragonrider/cache

Feature/property caching contract, in-memory TTL entries, a dual-store proxy, and optional store-to-cache polling.

Parent context: [../AGENTS.md](../AGENTS.md). Owning module: [dragon-rider-core](../../../../../../AGENTS.md). Project overview: [architecture/build guide](../../../../../../../AGENTS.md).

This is a leaf directory; there are no child directories in the inspected snapshot.

## Direct files

| File | Responsibility and useful details |
| --- | --- |
| [DRAGONRIDERCacheManager.java](DRAGONRIDERCacheManager.java) | Provider-neutral feature/property cache contract. |
| [DragonRiderCacheProxy.java](DragonRiderCacheProxy.java) | Implements both feature and property stores as a cache decorator over target stores, with optional polling. Methods: `startPolling`, `stopPolling`, `enable`, `disable`, `exist`, `createSchema`, `create`, `read`, `readAll`, `readAllGroups`. 42 distinct public/protected method names in total. |
| [InMemoryCacheEntry.java](InMemoryCacheEntry.java) | Cached value plus insertion time and time-to-live expiration check. Methods: `hasReachTimeToLive`. 3 distinct public/protected method names in total. |
| [InMemoryCacheManager.java](InMemoryCacheManager.java) | Local cache implementation; separate process memories do not provide distributed invalidation. Methods: `listCachedFeatureNames`, `clearFeatures`, `clearProperties`, `evictFeature`, `evictProperty`, `putFeature`, `putProperty`, `listCachedPropertyNames`. 15 distinct public/protected method names in total. |
| [package-info.java](package-info.java) | Package declaration/documentation; no executable class is declared. |
| [Store2CachePollingScheduler.java](Store2CachePollingScheduler.java) | Schedules recurring target-store to cache refresh work and controls its lifecycle. Methods: `newThread`, `start`, `stop`. 7 distinct public/protected method names in total. |
| [Store2CachePollingWorker.java](Store2CachePollingWorker.java) | Copies feature and property state from target stores into the cache. Methods: `run`. |

## Change guidance

- Check TTL, invalidation, and target-store delegation together. Local memory caches need explicit coordination when stores change in another process.

## Related project types imported here

| Type | Local consumers |
| --- | --- |
| [Feature](../core/Feature.java) | `DRAGONRIDERCacheManager`, `DragonRiderCacheProxy`, `InMemoryCacheManager`, `Store2CachePollingWorker` |
| [RelicVault](../core/RelicVault.java) | `DRAGONRIDERCacheManager`, `DragonRiderCacheProxy`, `Store2CachePollingScheduler`, `Store2CachePollingWorker` |
| [FeatureNotFoundException](../exception/FeatureNotFoundException.java) | `DRAGONRIDERCacheManager` |
| [EstateScroll](../property/EstateScroll.java) | `DRAGONRIDERCacheManager` |
| [Property](../property/Property.java) | `DRAGONRIDERCacheManager`, `DragonRiderCacheProxy`, `InMemoryCacheManager`, `Store2CachePollingWorker` |
| [PropertyStore](../property/store/PropertyStore.java) | `DragonRiderCacheProxy`, `Store2CachePollingScheduler`, `Store2CachePollingWorker` |
