<!-- Hierarchical repository guide. Keep paths and responsibilities aligned with the source. -->
# Agent guide: dragon-rider/dragon-rider-store-phoenix-nest/src/main/java/org/dragonrider/cache

Feature/property cache-provider integration. Redis/Jedis feature/property/audit storage and cache manager, with connection pooling and Sentinel support.

Parent context: [../AGENTS.md](../AGENTS.md). Owning module: [dragon-rider-store-phoenix-nest](../../../../../../AGENTS.md). Project overview: [architecture/build guide](../../../../../../../AGENTS.md).

This is a leaf directory; there are no child directories in the inspected snapshot.

## Direct files

| File | Responsibility and useful details |
| --- | --- |
| [DragonRiderCacheManagerPhoenixNest.java](DragonRiderCacheManagerPhoenixNest.java) | Redis/Jedis-backed feature/property cache implementation. Methods: `listCachedFeatureNames`, `clearFeatures`, `clearProperties`, `evictFeature`, `evictProperty`, `putFeature`, `putProperty`, `listCachedPropertyNames`. 18 distinct public/protected method names in total. |
| [package-info.java](package-info.java) | Package declaration/documentation; no executable class is declared. |

## Change guidance

- Check TTL, invalidation, and target-store delegation together. Local memory caches need explicit coordination when stores change in another process.

## Related project types imported here

| Type | Local consumers |
| --- | --- |
| [Feature](../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/core/Feature.java) | `DragonRiderCacheManagerPhoenixNest` |
| [Property](../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/property/Property.java) | `DragonRiderCacheManagerPhoenixNest` |
| [Util](../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/utils/Util.java) | `DragonRiderCacheManagerPhoenixNest` |
| [PhoenixNestConnection](../phoenixnest/PhoenixNestConnection.java) | `DragonRiderCacheManagerPhoenixNest` |
| [FeatureJsonParser](../../../../../../../dragon-rider-utils-json/src/main/java/org/dragonrider/utils/json/FeatureJsonParser.java) | `DragonRiderCacheManagerPhoenixNest` |
| [PropertyJsonParser](../../../../../../../dragon-rider-utils-json/src/main/java/org/dragonrider/utils/json/PropertyJsonParser.java) | `DragonRiderCacheManagerPhoenixNest` |
