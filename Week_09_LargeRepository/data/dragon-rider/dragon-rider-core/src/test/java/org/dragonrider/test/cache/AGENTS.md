<!-- Hierarchical repository guide. Keep paths and responsibilities aligned with the source. -->
# Agent guide: dragon-rider/dragon-rider-core/src/test/java/org/dragonrider/test/cache

Test package for cache lookup, invalidation, TTL behavior, provider contracts, and optional polling in dragon-rider-core.

Parent context: [../AGENTS.md](../AGENTS.md). Owning module: [dragon-rider-core](../../../../../../../AGENTS.md). Project overview: [architecture/build guide](../../../../../../../../AGENTS.md).

This is a leaf directory; there are no child directories in the inspected snapshot.

## Direct files

| File | Responsibility and useful details |
| --- | --- |
| [CacheProxyTest.java](CacheProxyTest.java) | JUnit test class with 5 local @Test methods. Declaration: `public class CacheProxyTest`. Methods: `testCacheProxyNullTriggerException`, `testCacheProxyNullTriggerException2`, `testCacheProxyManager`, `testCacheProxyManagerProperty`, `testCacheProxy`. |
| [CacheProxyWithPollingTest.java](CacheProxyWithPollingTest.java) | JUnit test class with 4 local @Test methods. Declaration: `public class CacheProxyWithPollingTest`. Methods: `testCacheProxyManagerProperty`, `testStartCacheProxy`, `testStopCacheProxy`, `testCacheProxyManagerPropertyDuringRefresh`, `call`. |
| [InMemoryCacheTest.java](InMemoryCacheTest.java) | JUnit test class with 22 local @Test methods. Declaration: `public class InMemoryCacheTest extends CoreRelicVaultTestSupport`. Methods: `initStore`, `testInitializations`, `testPutNullisIlegal`, `testPutNullisIlegal2`, `testPutNullPropertyisIlegal`, `testPutNullFeatureId`, `testPutNullFeatureId1`, `testPutNullPropertyName`, `testPutEmptyFeatureId`, `testPutEmptyPropertyName`. 23 distinct public/protected method names in total. |

## Change guidance

- Reuse the module test setup and shared contract superclasses; inspect inherited tests as well as local @Test methods.
- Keep referenced XML, SQL, properties, or backend fixtures aligned with test initialization. Integration naming and lifecycle are described in the module/project guides.

## Related project types imported here

| Type | Local consumers |
| --- | --- |
| [DragonRider](../../../../../../main/java/org/dragonrider/DragonRider.java) | `CacheProxyTest` |
| [DRAGONRIDERCacheManager](../../../../../../main/java/org/dragonrider/cache/DRAGONRIDERCacheManager.java) | `CacheProxyTest`, `CacheProxyWithPollingTest` |
| [DragonRiderCacheProxy](../../../../../../main/java/org/dragonrider/cache/DragonRiderCacheProxy.java) | `CacheProxyTest`, `CacheProxyWithPollingTest`, `InMemoryCacheTest` |
| [InMemoryCacheManager](../../../../../../main/java/org/dragonrider/cache/InMemoryCacheManager.java) | `CacheProxyTest`, `CacheProxyWithPollingTest`, `InMemoryCacheTest` |
| [Store2CachePollingScheduler](../../../../../../main/java/org/dragonrider/cache/Store2CachePollingScheduler.java) | `CacheProxyWithPollingTest` |
| [Feature](../../../../../../main/java/org/dragonrider/core/Feature.java) | `CacheProxyTest`, `InMemoryCacheTest` |
| [RelicVault](../../../../../../main/java/org/dragonrider/core/RelicVault.java) | `CacheProxyWithPollingTest`, `InMemoryCacheTest` |
| [EstateScroll](../../../../../../main/java/org/dragonrider/property/EstateScroll.java) | `CacheProxyTest`, `InMemoryCacheTest` |
| [Property](../../../../../../main/java/org/dragonrider/property/Property.java) | `CacheProxyTest`, `CacheProxyWithPollingTest` |
| [PropertyLogLevel](../../../../../../main/java/org/dragonrider/property/PropertyLogLevel.java) | `CacheProxyTest` |
| [InMemoryPropertyStore](../../../../../../main/java/org/dragonrider/property/store/InMemoryPropertyStore.java) | `CacheProxyTest`, `CacheProxyWithPollingTest`, `InMemoryCacheTest` |
| [PropertyStore](../../../../../../main/java/org/dragonrider/property/store/PropertyStore.java) | `CacheProxyWithPollingTest` |
| [InMemoryRelicVault](../../../../../../main/java/org/dragonrider/store/InMemoryRelicVault.java) | `CacheProxyTest`, `CacheProxyWithPollingTest`, `InMemoryCacheTest` |
| [CoreRelicVaultTestSupport](../store/CoreRelicVaultTestSupport.java) | `InMemoryCacheTest` |
