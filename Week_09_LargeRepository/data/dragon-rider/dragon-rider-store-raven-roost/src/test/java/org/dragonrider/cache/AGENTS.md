<!-- Hierarchical repository guide. Keep paths and responsibilities aligned with the source. -->
# Agent guide: dragon-rider/dragon-rider-store-raven-roost/src/test/java/org/dragonrider/cache

Test package for cache lookup, invalidation, TTL behavior, provider contracts, and optional polling in dragon-rider-store-raven-roost.

Parent context: [../AGENTS.md](../AGENTS.md). Owning module: [dragon-rider-store-raven-roost](../../../../../../AGENTS.md). Project overview: [architecture/build guide](../../../../../../../AGENTS.md).

This is a leaf directory; there are no child directories in the inspected snapshot.

## Direct files

| File | Responsibility and useful details |
| --- | --- |
| [RavenRoostCacheManagerTest.java](RavenRoostCacheManagerTest.java) | Test subclass or test support; inherited coverage may come from its superclass. Declaration: `public class RavenRoostCacheManagerTest extends AbstractCacheManagerJUnitTest`. Methods: `getCacheManager`. |
| [RavenRoostCacheManagerTest2.java](RavenRoostCacheManagerTest2.java) | JUnit test class with 1 local @Test method. Declaration: `public class RavenRoostCacheManagerTest2`. Methods: `initialize`, `testPlayingWithCache`, `clearCache`. |
| [RavenRoostCacheProviderBisTest.java](RavenRoostCacheProviderBisTest.java) | JUnit test class with 1 local @Test method. Declaration: `public class RavenRoostCacheProviderBisTest extends PropertyStoreTestSupport`. Methods: `initPropertyStore`, `tearDown`, `listCache`. |
| [RavenRoostCacheProviderTest.java](RavenRoostCacheProviderTest.java) | JUnit test class with 1 local @Test method. Declaration: `public class RavenRoostCacheProviderTest extends RelicVaultTestSupport`. Methods: `initStore`, `tearDown`, `initCacheProvider`. |

## Change guidance

- Reuse the module test setup and shared contract superclasses; inspect inherited tests as well as local @Test methods.
- Keep referenced XML, SQL, properties, or backend fixtures aligned with test initialization. Integration naming and lifecycle are described in the module/project guides.

## Related project types imported here

| Type | Local consumers |
| --- | --- |
| [DragonRider](../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/DragonRider.java) | `RavenRoostCacheManagerTest2` |
| [Feature](../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/core/Feature.java) | `RavenRoostCacheManagerTest2` |
| [RelicVault](../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/core/RelicVault.java) | `RavenRoostCacheProviderBisTest`, `RavenRoostCacheProviderTest` |
| [InMemoryPropertyStore](../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/property/store/InMemoryPropertyStore.java) | `RavenRoostCacheProviderBisTest`, `RavenRoostCacheProviderTest` |
| [PropertyStore](../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/property/store/PropertyStore.java) | `RavenRoostCacheProviderBisTest`, `RavenRoostCacheProviderTest` |
| [InMemoryRelicVault](../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/store/InMemoryRelicVault.java) | `RavenRoostCacheProviderBisTest`, `RavenRoostCacheProviderTest` |
| [AbstractCacheManagerJUnitTest](../../../../../../../dragon-rider-test/src/main/java/org/dragonrider/test/cache/AbstractCacheManagerJUnitTest.java) | `RavenRoostCacheManagerTest` |
| [PropertyStoreTestSupport](../../../../../../../dragon-rider-test/src/main/java/org/dragonrider/test/propertystore/PropertyStoreTestSupport.java) | `RavenRoostCacheProviderBisTest` |
| [RelicVaultTestSupport](../../../../../../../dragon-rider-test/src/main/java/org/dragonrider/test/store/RelicVaultTestSupport.java) | `RavenRoostCacheProviderTest` |
