<!-- Hierarchical repository guide. Keep paths and responsibilities aligned with the source. -->
# Agent guide: dragon-rider/dragon-rider-store-rune-coffer/src/test/java/org/dragonrider/propertystore

Test package and support fixtures for jSR-107/JCache cache-manager abstraction and feature/property stores reused by the Ignite and Hazelcast integrations.

Parent context: [../AGENTS.md](../AGENTS.md). Owning module: [dragon-rider-store-rune-coffer](../../../../../../AGENTS.md). Project overview: [architecture/build guide](../../../../../../../AGENTS.md).

This is a leaf directory; there are no child directories in the inspected snapshot.

## Direct files

| File | Responsibility and useful details |
| --- | --- |
| [PropertyStoreRuneCofferTest.java](PropertyStoreRuneCofferTest.java) | JUnit test class with 35 local @Test methods. Declaration: `public class PropertyStoreRuneCofferTest`. Methods: `initPropertyStore`, `testRequired`, `existKONull`, `existKOEmpty`, `existfalse`, `addPropertyOKsimple`, `addPropertyOKLogLevel`, `addPropertyOKDate`, `addPropertyKOAlreadyExist`, `addPropertyKONull`. 37 distinct public/protected method names in total. |
| [PropertyStoreRuneCofferTestRICache.java](PropertyStoreRuneCofferTestRICache.java) | Test fixture, example, or helper used by this module tests. Declaration: `public class PropertyStoreRuneCofferTestRICache extends PropertyStoreTestSupport`. Methods: `initPropertyStore`. |

## Change guidance

- Reuse the module test setup and shared contract superclasses; inspect inherited tests as well as local @Test methods.
- Keep referenced XML, SQL, properties, or backend fixtures aligned with test initialization. Integration naming and lifecycle are described in the module/project guides.

## Related project types imported here

| Type | Local consumers |
| --- | --- |
| [RelicVault](../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/core/RelicVault.java) | `PropertyStoreRuneCofferTest` |
| [PropertyAlreadyExistException](../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/exception/PropertyAlreadyExistException.java) | `PropertyStoreRuneCofferTest` |
| [PropertyNotFoundException](../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/exception/PropertyNotFoundException.java) | `PropertyStoreRuneCofferTest` |
| [EstateScroll](../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/property/EstateScroll.java) | `PropertyStoreRuneCofferTest` |
| [Property](../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/property/Property.java) | `PropertyStoreRuneCofferTest` |
| [PropertyDate](../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/property/PropertyDate.java) | `PropertyStoreRuneCofferTest` |
| [PropertyLogLevel](../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/property/PropertyLogLevel.java) | `PropertyStoreRuneCofferTest` |
| [PropertyStore](../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/property/store/PropertyStore.java) | `PropertyStoreRuneCofferTest`, `PropertyStoreRuneCofferTestRICache` |
| [InMemoryRelicVault](../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/store/InMemoryRelicVault.java) | `PropertyStoreRuneCofferTest` |
| [PropertyStoreRuneCoffer](../../../../../main/java/org/dragonrider/store/PropertyStoreRuneCoffer.java) | `PropertyStoreRuneCofferTest`, `PropertyStoreRuneCofferTestRICache` |
| [PropertyStoreTestSupport](../../../../../../../dragon-rider-test/src/main/java/org/dragonrider/test/propertystore/PropertyStoreTestSupport.java) | `PropertyStoreRuneCofferTestRICache` |
