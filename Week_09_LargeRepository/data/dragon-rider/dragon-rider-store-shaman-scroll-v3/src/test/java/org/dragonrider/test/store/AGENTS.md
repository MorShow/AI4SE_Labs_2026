<!-- Hierarchical repository guide. Keep paths and responsibilities aligned with the source. -->
# Agent guide: dragon-rider/dragon-rider-store-shaman-scroll-v3/src/test/java/org/dragonrider/test/store

Test package for feature/property store operations, shared adapter contracts, schema setup, and error handling in dragon-rider-store-shaman-scroll-v3.

Parent context: [../AGENTS.md](../AGENTS.md). Owning module: [dragon-rider-store-shaman-scroll-v3](../../../../../../../AGENTS.md). Project overview: [architecture/build guide](../../../../../../../../AGENTS.md).

This is a leaf directory; there are no child directories in the inspected snapshot.

## Direct files

| File | Responsibility and useful details |
| --- | --- |
| [DBObjectBuilderTest.java](DBObjectBuilderTest.java) | JUnit test class with 2 local @Test methods. Declaration: `public class DBObjectBuilderTest`. Methods: `tesDBBuilder`, `testMongoEventMapper`. |
| [PropertyStoreMongoCollectionCore1Test.java](PropertyStoreMongoCollectionCore1Test.java) | JUnit test class with 1 local @Test method. Declaration: `public class PropertyStoreMongoCollectionCore1Test extends PropertyStoreTestSupport`. Methods: `initPropertyStore`, `testInit`. |
| [RelicVaultMongoCollectionCore1Test.java](RelicVaultMongoCollectionCore1Test.java) | JUnit test class with 1 local @Test method. Declaration: `public class RelicVaultMongoCollectionCore1Test extends RelicVaultTestSupport`. Methods: `initStore`, `emptyListAttributes`. |

## Change guidance

- Reuse the module test setup and shared contract superclasses; inspect inherited tests as well as local @Test methods.
- Keep referenced XML, SQL, properties, or backend fixtures aligned with test initialization. Integration naming and lifecycle are described in the module/project guides.

## Related project types imported here

| Type | Local consumers |
| --- | --- |
| [Event](../../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/audit/Event.java) | `DBObjectBuilderTest` |
| [EventConstants](../../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/audit/EventConstants.java) | `DBObjectBuilderTest` |
| [RelicVault](../../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/core/RelicVault.java) | `RelicVaultMongoCollectionCore1Test` |
| [PropertyStore](../../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/property/store/PropertyStore.java) | `PropertyStoreMongoCollectionCore1Test` |
| [FeatureDocumentBuilder](../../../../../../main/java/org/dragonrider/mongo/mapper/FeatureDocumentBuilder.java) | `DBObjectBuilderTest` |
| [MongoEventMapper](../../../../../../main/java/org/dragonrider/mongo/mapper/MongoEventMapper.java) | `DBObjectBuilderTest` |
| [PropertyDocumentBuilder](../../../../../../main/java/org/dragonrider/mongo/mapper/PropertyDocumentBuilder.java) | `PropertyStoreMongoCollectionCore1Test` |
| [PropertyStoreMongo](../../../../../../main/java/org/dragonrider/mongo/store/PropertyStoreMongo.java) | `PropertyStoreMongoCollectionCore1Test` |
| [RelicVaultMongo](../../../../../../main/java/org/dragonrider/mongo/store/RelicVaultMongo.java) | `RelicVaultMongoCollectionCore1Test` |
| [PropertyStoreTestSupport](../../../../../../../../dragon-rider-test/src/main/java/org/dragonrider/test/propertystore/PropertyStoreTestSupport.java) | `PropertyStoreMongoCollectionCore1Test` |
