<!-- Hierarchical repository guide. Keep paths and responsibilities aligned with the source. -->
# Agent guide: dragon-rider/dragon-rider-test/src/test/java/org/dragonrider/test/store

Test package for feature/property store operations, shared adapter contracts, schema setup, and error handling in dragon-rider-test.

Parent context: [../AGENTS.md](../AGENTS.md). Owning module: [dragon-rider-test](../../../../../../../AGENTS.md). Project overview: [architecture/build guide](../../../../../../../../AGENTS.md).

This is a leaf directory; there are no child directories in the inspected snapshot.

## Direct files

| File | Responsibility and useful details |
| --- | --- |
| [AbstractCacheManagerTest.java](AbstractCacheManagerTest.java) | JUnit test class with 4 local @Test methods. Declaration: `public class AbstractCacheManagerTest`. Methods: `testAbstractCacheManagerForCoverage`, `testPropertyStoreCoverage`, `initPropertyStore`, `testRelicVaultCoverage`, `initStore`, `testError`. 7 distinct public/protected method names in total. |
| [InMemoryEventStoreTest.java](InMemoryEventStoreTest.java) | Test subclass or test support; inherited coverage may come from its superclass. Declaration: `public class InMemoryEventStoreTest extends EventRepositoryTestSupport`. Methods: `initRepository`. |
| [InMemoryFeatureCache.java](InMemoryFeatureCache.java) | Test fixture, example, or helper used by this module tests. Declaration: `public class InMemoryFeatureCache extends AbstractCacheManagerJUnitTest`. Methods: `getCacheManager`. |
| [InMemoryPropertyStoreTest.java](InMemoryPropertyStoreTest.java) | JUnit test class with 15 local @Test methods. Declaration: `public class InMemoryPropertyStoreTest extends PropertyStoreTestSupport`. Methods: `initPropertyStore`, `existfilled`, `valueFixed`, `testProperty`, `testInheritMethods`, `testInitStores`, `testWithInvalidFileFailed`, `testWithInvalidFileFailed2`, `testInvalidXML`, `testListProperties`. 17 distinct public/protected method names in total. |
| [InMemoryRelicVaultTest.java](InMemoryRelicVaultTest.java) | JUnit test class with 3 local @Test methods. Declaration: `public class InMemoryRelicVaultTest extends RelicVaultTestSupport`. Methods: `initStore`, `testUnitFeatureInitialization3`, `testWithInvalidFileFailed`, `testWithInvalidFileFailed2`. |
| [MockPropertyStore.java](MockPropertyStore.java) | Test fixture, example, or helper used by this module tests. Declaration: `public class MockPropertyStore implements PropertyStore`. Methods: `existProperty`, `createProperty`, `readProperty`, `updateProperty`, `deleteProperty`, `readAllProperties`, `listPropertyNames`, `clear`, `importProperties`, `createSchema`. 11 distinct public/protected method names in total. |
| [MockRelicVault.java](MockRelicVault.java) | Test fixture, example, or helper used by this module tests. Declaration: `public class MockRelicVault implements RelicVault`. Methods: `enable`, `disable`, `exist`, `create`, `read`, `readAll`, `delete`, `update`, `grantRoleOnFeature`, `removeRoleFromFeature`. 20 distinct public/protected method names in total. |

## Change guidance

- Reuse the module test setup and shared contract superclasses; inspect inherited tests as well as local @Test methods.
- Keep referenced XML, SQL, properties, or backend fixtures aligned with test initialization. Integration naming and lifecycle are described in the module/project guides.

## Related project types imported here

| Type | Local consumers |
| --- | --- |
| [DragonRider](../../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/DragonRider.java) | `InMemoryPropertyStoreTest` |
| [EventRepository](../../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/audit/repository/EventRepository.java) | `InMemoryEventStoreTest` |
| [InMemoryEventRepository](../../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/audit/repository/InMemoryEventRepository.java) | `InMemoryEventStoreTest` |
| [DRAGONRIDERCacheManager](../../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/cache/DRAGONRIDERCacheManager.java) | `AbstractCacheManagerTest`, `InMemoryFeatureCache` |
| [InMemoryCacheManager](../../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/cache/InMemoryCacheManager.java) | `AbstractCacheManagerTest`, `InMemoryFeatureCache` |
| [Feature](../../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/core/Feature.java) | `MockRelicVault` |
| [RelicVault](../../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/core/RelicVault.java) | `AbstractCacheManagerTest`, `InMemoryRelicVaultTest`, `MockRelicVault` |
| [EstateScroll](../../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/property/EstateScroll.java) | `InMemoryPropertyStoreTest`, `MockPropertyStore` |
| [Property](../../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/property/Property.java) | `InMemoryPropertyStoreTest`, `MockPropertyStore` |
| [PropertyDate](../../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/property/PropertyDate.java) | `InMemoryPropertyStoreTest` |
| [InMemoryPropertyStore](../../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/property/store/InMemoryPropertyStore.java) | `InMemoryPropertyStoreTest` |
| [PropertyStore](../../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/property/store/PropertyStore.java) | `AbstractCacheManagerTest`, `InMemoryPropertyStoreTest`, `MockPropertyStore` |
| [InMemoryRelicVault](../../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/store/InMemoryRelicVault.java) | `InMemoryRelicVaultTest` |
| [EventRepositoryTestSupport](../../../../../../main/java/org/dragonrider/test/audit/EventRepositoryTestSupport.java) | `InMemoryEventStoreTest` |
| [AbstractCacheManagerJUnitTest](../../../../../../main/java/org/dragonrider/test/cache/AbstractCacheManagerJUnitTest.java) | `AbstractCacheManagerTest`, `InMemoryFeatureCache` |
| [PropertyStoreTestSupport](../../../../../../main/java/org/dragonrider/test/propertystore/PropertyStoreTestSupport.java) | `AbstractCacheManagerTest`, `InMemoryPropertyStoreTest` |
