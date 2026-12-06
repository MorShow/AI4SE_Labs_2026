<!-- Hierarchical repository guide. Keep paths and responsibilities aligned with the source. -->
# Agent guide: dragon-rider/dragon-rider-store-willow-ledger/src/test/java/org/dragonrider/test/store

Test package for feature/property store operations, shared adapter contracts, schema setup, and error handling in dragon-rider-store-willow-ledger.

Parent context: [../AGENTS.md](../AGENTS.md). Owning module: [dragon-rider-store-willow-ledger](../../../../../../../AGENTS.md). Project overview: [architecture/build guide](../../../../../../../../AGENTS.md).

This is a leaf directory; there are no child directories in the inspected snapshot.

## Direct files

| File | Responsibility and useful details |
| --- | --- |
| [TestWillowLedgerErrors.java](TestWillowLedgerErrors.java) | JUnit test class with 2 local @Test methods. Declaration: `public class TestWillowLedgerErrors`. Methods: `testErrorOnDataSource`, `testErrorOnDataSourceProperty`. |
| [WillowLedgerEmbedDataSourceStoreTest.java](WillowLedgerEmbedDataSourceStoreTest.java) | Test subclass or test support; inherited coverage may come from its superclass. Declaration: `public class WillowLedgerEmbedDataSourceStoreTest extends RelicVaultTestSupport`. Methods: `initStore`, `tearDown`. 3 distinct public/protected method names in total. |
| [WillowLedgerEventRepositoryTest.java](WillowLedgerEventRepositoryTest.java) | Test subclass or test support; inherited coverage may come from its superclass. Declaration: `public class WillowLedgerEventRepositoryTest extends EventRepositoryTestSupport`. Methods: `initRepository`, `tearDown`. 3 distinct public/protected method names in total. |
| [WillowLedgerPropertyStorePrefixTest.java](WillowLedgerPropertyStorePrefixTest.java) | Test subclass or test support; inherited coverage may come from its superclass. Declaration: `public class WillowLedgerPropertyStorePrefixTest extends PropertyStoreTestSupport`. Methods: `initPropertyStore`, `tearDown`. 3 distinct public/protected method names in total. |
| [WillowLedgerPropertyStoreTest.java](WillowLedgerPropertyStoreTest.java) | Test subclass or test support; inherited coverage may come from its superclass. Declaration: `public class WillowLedgerPropertyStoreTest extends PropertyStoreTestSupport`. Methods: `initPropertyStore`, `tearDown`. 3 distinct public/protected method names in total. |
| [WillowLedgerRelicVaultPrefixTest.java](WillowLedgerRelicVaultPrefixTest.java) | Test subclass or test support; inherited coverage may come from its superclass. Declaration: `public class WillowLedgerRelicVaultPrefixTest extends RelicVaultTestSupport`. Methods: `initStore`, `tearDown`. 3 distinct public/protected method names in total. |
| [WillowLedgerRelicVaultTest.java](WillowLedgerRelicVaultTest.java) | Test subclass or test support; inherited coverage may come from its superclass. Declaration: `public class WillowLedgerRelicVaultTest extends RelicVaultTestSupport`. Methods: `initStore`, `tearDown`. 3 distinct public/protected method names in total. |
| [WillowLedgerRelicVaultTestInitXml.java](WillowLedgerRelicVaultTestInitXml.java) | Test fixture, example, or helper used by this module tests. Declaration: `public class WillowLedgerRelicVaultTestInitXml extends RelicVaultTestSupport`. Methods: `initStore`, `tearDown`. 3 distinct public/protected method names in total. |
| [WillowLedgerStoresCreateSchema.java](WillowLedgerStoresCreateSchema.java) | JUnit test class with 2 local @Test methods. Declaration: `public class WillowLedgerStoresCreateSchema`. Methods: `initStore`, `tearDown`, `testCreateSchema`, `testCreateTablesWithDataBaseSchema`. 5 distinct public/protected method names in total. |
| [WillowLedgerXMLDataSourceStoreTest.java](WillowLedgerXMLDataSourceStoreTest.java) | JUnit test class with 7 local @Test methods. Declaration: `public class WillowLedgerXMLDataSourceStoreTest extends RelicVaultTestSupport`. Methods: `initStore`, `testStoreHasBeenInitialized`, `testRemoveFromGroupFeatureDoeNotExist`, `testReadAllGroup`, `testUpdateFlipLessAutorisation`, `testGrantRoleToFeatureRoleDoesNotExist`, `testUpdateEditPropertyAddFixedValues`, `testUpdateEditPropertyRemoveFixedValues`. |

## Change guidance

- Reuse the module test setup and shared contract superclasses; inspect inherited tests as well as local @Test methods.
- Keep referenced XML, SQL, properties, or backend fixtures aligned with test initialization. Integration naming and lifecycle are described in the module/project guides.

## Related project types imported here

| Type | Local consumers |
| --- | --- |
| [EventRepository](../../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/audit/repository/EventRepository.java) | `WillowLedgerEventRepositoryTest` |
| [Feature](../../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/core/Feature.java) | `WillowLedgerXMLDataSourceStoreTest` |
| [RelicVault](../../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/core/RelicVault.java) | `WillowLedgerEmbedDataSourceStoreTest`, `WillowLedgerRelicVaultPrefixTest`, `WillowLedgerRelicVaultTest`, `WillowLedgerRelicVaultTestInitXml`, `WillowLedgerXMLDataSourceStoreTest` |
| [FeatureNotFoundException](../../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/exception/FeatureNotFoundException.java) | `WillowLedgerXMLDataSourceStoreTest` |
| [EstateScroll](../../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/property/EstateScroll.java) | `WillowLedgerXMLDataSourceStoreTest` |
| [PropertyInt](../../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/property/PropertyInt.java) | `WillowLedgerXMLDataSourceStoreTest` |
| [PropertyStore](../../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/property/store/PropertyStore.java) | `WillowLedgerEventRepositoryTest`, `WillowLedgerPropertyStorePrefixTest`, `WillowLedgerPropertyStoreTest` |
| [JdbcQueryBuilder](../../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/store/JdbcQueryBuilder.java) | `WillowLedgerPropertyStorePrefixTest`, `WillowLedgerRelicVaultPrefixTest`, `WillowLedgerStoresCreateSchema` |
| [JdbcUtils](../../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/utils/JdbcUtils.java) | `WillowLedgerStoresCreateSchema` |
| [Util](../../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/utils/Util.java) | `WillowLedgerXMLDataSourceStoreTest` |
| [AuditLedger](../../../../../../main/java/org/dragonrider/willowledger/store/AuditLedger.java) | `WillowLedgerEventRepositoryTest` |
| [CustodyLedger](../../../../../../main/java/org/dragonrider/willowledger/store/CustodyLedger.java) | `TestWillowLedgerErrors`, `WillowLedgerPropertyStorePrefixTest`, `WillowLedgerPropertyStoreTest`, `WillowLedgerStoresCreateSchema` |
| [TreasuryLedger](../../../../../../main/java/org/dragonrider/willowledger/store/TreasuryLedger.java) | `TestWillowLedgerErrors`, `WillowLedgerEmbedDataSourceStoreTest`, `WillowLedgerRelicVaultPrefixTest`, `WillowLedgerRelicVaultTest`, `WillowLedgerRelicVaultTestInitXml`, `WillowLedgerStoresCreateSchema` |
| [EventRepositoryTestSupport](../../../../../../../../dragon-rider-test/src/main/java/org/dragonrider/test/audit/EventRepositoryTestSupport.java) | `WillowLedgerEventRepositoryTest` |
| [PropertyStoreTestSupport](../../../../../../../../dragon-rider-test/src/main/java/org/dragonrider/test/propertystore/PropertyStoreTestSupport.java) | `WillowLedgerPropertyStorePrefixTest`, `WillowLedgerPropertyStoreTest` |
