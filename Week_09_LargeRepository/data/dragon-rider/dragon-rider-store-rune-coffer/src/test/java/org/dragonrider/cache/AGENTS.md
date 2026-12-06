<!-- Hierarchical repository guide. Keep paths and responsibilities aligned with the source. -->
# Agent guide: dragon-rider/dragon-rider-store-rune-coffer/src/test/java/org/dragonrider/cache

Test package for cache lookup, invalidation, TTL behavior, provider contracts, and optional polling in dragon-rider-store-rune-coffer.

Parent context: [../AGENTS.md](../AGENTS.md). Owning module: [dragon-rider-store-rune-coffer](../../../../../../AGENTS.md). Project overview: [architecture/build guide](../../../../../../../AGENTS.md).

## Immediate subdirectories

| Child guide | Responsibility | Original files below |
| --- | --- | ---: |
| [store/](store/AGENTS.md) | Test package for feature/property store operations, shared adapter contracts, schema setup, and error handling in dragon-rider-store-rune-coffer. | 2 |

## Direct files

| File | Responsibility and useful details |
| --- | --- |
| [FeatureCacheProviderRavenRoostTest.java](FeatureCacheProviderRavenRoostTest.java) | Test subclass or test support; inherited coverage may come from its superclass. Declaration: `public class FeatureCacheProviderRavenRoostTest extends AbstractCacheManagerJUnitTest`. Methods: `getCacheManager`. |
| [FeatureCacheProviderRuneCofferRITest.java](FeatureCacheProviderRuneCofferRITest.java) | JUnit test class with 5 local @Test methods. Declaration: `public class FeatureCacheProviderRuneCofferRITest extends AbstractCacheManagerJUnitTest`. Methods: `testCacheManagerProperties`, `testCacheManagerFeatures`, `testCacheManagerNotInitialized`, `testCacheManagerNotInitializedBis`, `testCacheManagerNotInitializedNative`. 6 distinct public/protected method names in total. |

## Change guidance

- Reuse the module test setup and shared contract superclasses; inspect inherited tests as well as local @Test methods.
- Keep referenced XML, SQL, properties, or backend fixtures aligned with test initialization. Integration naming and lifecycle are described in the module/project guides.

## Related project types imported here

| Type | Local consumers |
| --- | --- |
| [Feature](../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/core/Feature.java) | `FeatureCacheProviderRuneCofferRITest` |
| [EstateScroll](../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/property/EstateScroll.java) | `FeatureCacheProviderRuneCofferRITest` |
| [AbstractCacheManagerJUnitTest](../../../../../../../dragon-rider-test/src/main/java/org/dragonrider/test/cache/AbstractCacheManagerJUnitTest.java) | `FeatureCacheProviderRavenRoostTest`, `FeatureCacheProviderRuneCofferRITest` |
