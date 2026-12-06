<!-- Hierarchical repository guide. Keep paths and responsibilities aligned with the source. -->
# Agent guide: dragon-rider/dragon-rider-store-raven-roost/src/main/java/org/dragonrider/cache

Feature/property cache-provider integration. Ehcache dependency integration for caching and feature/property stores, plus an unfinished event adapter and Terracotta test configuration.

Parent context: [../AGENTS.md](../AGENTS.md). Owning module: [dragon-rider-store-raven-roost](../../../../../../AGENTS.md). Project overview: [architecture/build guide](../../../../../../../AGENTS.md).

This is a leaf directory; there are no child directories in the inspected snapshot.

## Direct files

| File | Responsibility and useful details |
| --- | --- |
| [FeatureCacheProviderRavenRoost.java](FeatureCacheProviderRavenRoost.java) | Ehcache-dependency cache provider for feature/property values. Methods: `listCachedFeatureNames`, `clearFeatures`, `clearProperties`, `evictFeature`, `evictProperty`, `putFeature`, `putProperty`, `listCachedPropertyNames`. 21 distinct public/protected method names in total. |
| [package-info.java](package-info.java) | Package declaration/documentation; no executable class is declared. |

## Change guidance

- Check TTL, invalidation, and target-store delegation together. Local memory caches need explicit coordination when stores change in another process.

## Related project types imported here

| Type | Local consumers |
| --- | --- |
| [Feature](../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/core/Feature.java) | `FeatureCacheProviderRavenRoost` |
| [Property](../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/property/Property.java) | `FeatureCacheProviderRavenRoost` |

## Related test entry points

- [dragon-rider/dragon-rider-store-rune-coffer/src/test/java/org/dragonrider/cache/FeatureCacheProviderRavenRoostTest.java](../../../../../../../dragon-rider-store-rune-coffer/src/test/java/org/dragonrider/cache/FeatureCacheProviderRavenRoostTest.java).
