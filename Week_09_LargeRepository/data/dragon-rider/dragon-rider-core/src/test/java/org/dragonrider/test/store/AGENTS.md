<!-- Hierarchical repository guide. Keep paths and responsibilities aligned with the source. -->
# Agent guide: dragon-rider/dragon-rider-core/src/test/java/org/dragonrider/test/store

Test package for feature/property store operations, shared adapter contracts, schema setup, and error handling in dragon-rider-core.

Parent context: [../AGENTS.md](../AGENTS.md). Owning module: [dragon-rider-core](../../../../../../../AGENTS.md). Project overview: [architecture/build guide](../../../../../../../../AGENTS.md).

This is a leaf directory; there are no child directories in the inspected snapshot.

## Direct files

| File | Responsibility and useful details |
| --- | --- |
| [CoreRelicVaultTestSupport.java](CoreRelicVaultTestSupport.java) | JUnit test class with 82 local @Test methods. Declaration: `public abstract class CoreRelicVaultTestSupport implements TestConstantsDragonRider`. Methods: `initStore`, `testStoreHasBeenInitialized`, `testReadAllFeatures`, `testReadNull`, `testReadEmpty`, `testReadFullFeature`, `testReadDoesNotExist`, `testEnableNull`, `testEnableEmpty`, `testEnableFeatureDoesNotExist`. 84 distinct public/protected method names in total. |
| [InMemoryRelicVaultTest.java](InMemoryRelicVaultTest.java) | JUnit test class with 10 local @Test methods. Declaration: `public class InMemoryRelicVaultTest extends CoreRelicVaultTestSupport`. Methods: `initStore`, `testUnitFeatureInitialization`, `testUnitFeatureInitialization2`, `testUnitFeatureInitialization3`, `testUnitFeatureInitialization5`, `testUnitFeatureInitialization6`, `testUnitFeatureInitialization4`, `testDonotImportEmpty`, `testDonotImportNull`, `testDonotImportInvalid`. 11 distinct public/protected method names in total. |
| [JdbcFeatureDataSourceTest.java](JdbcFeatureDataSourceTest.java) | JUnit test class with 7 local @Test methods. Declaration: `public class JdbcFeatureDataSourceTest extends CoreRelicVaultTestSupport`. Methods: `initStore`, `testClose2Times`, `testClosess`, `testClosePS`, `testCloseRS`, `testCloseConn`, `testRollback`, `testDS`. 9 distinct public/protected method names in total. |
| [RelicLedgerCoreTest.java](RelicLedgerCoreTest.java) | JUnit test class with 4 local @Test methods. Declaration: `public class RelicLedgerCoreTest extends CoreRelicVaultTestSupport`. Methods: `initStore`, `tearDown`, `testRemoveFromGroupInvalidGroup`, `readDoesNotExist`, `testQueryBuilder`, `readGroupDoesNotExist`. 7 distinct public/protected method names in total. |
| [RelicLedgerErrorTest.java](RelicLedgerErrorTest.java) | JUnit test class with 17 local @Test methods. Declaration: `public class RelicLedgerErrorTest`. Methods: `testExecuteUpdate`, `testgetiStableExist`, `testJdbcUtilCloseStatement`, `testgetExistKO`, `testgetReadKO`, `testgetReadGroupKO`, `testCreateKO`, `tesDeleteKO`, `testreadAllKO`, `testClearKO`. 17 distinct public/protected method names in total. |
| [RelicLedgerPrefixTest.java](RelicLedgerPrefixTest.java) | JUnit test class with 1 local @Test method. Declaration: `public class RelicLedgerPrefixTest extends CoreRelicVaultTestSupport`. Methods: `initStore`, `tearDown`, `testRemoveFromGroupInvalidGroup`. 4 distinct public/protected method names in total. |
| [RelicLedgerSchemaTest.java](RelicLedgerSchemaTest.java) | JUnit test class with 4 local @Test methods. Declaration: `public class RelicLedgerSchemaTest`. Methods: `initStore`, `tearDown`, `testCreateSchema`, `testworkWithSchema`, `testCreateCustomProperties`, `testCreateTablesWithDataBaseSchema`. 7 distinct public/protected method names in total. |
| [RelicLedgerTestInvalidData.java](RelicLedgerTestInvalidData.java) | JUnit test class with 2 local @Test methods. Declaration: `public class RelicLedgerTestInvalidData`. Methods: `testReadInvalid`, `testInvalidStrategy`, `tearDown`. 4 distinct public/protected method names in total. |
| [RelicLedgerXmlTest.java](RelicLedgerXmlTest.java) | Test subclass or test support; inherited coverage may come from its superclass. Declaration: `public class RelicLedgerXmlTest extends CoreRelicVaultTestSupport`. Methods: `initStore`, `tearDown`. |

## Change guidance

- Reuse the module test setup and shared contract superclasses; inspect inherited tests as well as local @Test methods.
- Keep referenced XML, SQL, properties, or backend fixtures aligned with test initialization. Integration naming and lifecycle are described in the module/project guides.

## Related project types imported here

| Type | Local consumers |
| --- | --- |
| [DragonRider](../../../../../../main/java/org/dragonrider/DragonRider.java) | `CoreRelicVaultTestSupport` |
| [EventQueryDefinition](../../../../../../main/java/org/dragonrider/audit/EventQueryDefinition.java) | `RelicLedgerCoreTest` |
| [Feature](../../../../../../main/java/org/dragonrider/core/Feature.java) | `CoreRelicVaultTestSupport`, `InMemoryRelicVaultTest`, `RelicLedgerErrorTest`, `RelicLedgerSchemaTest` |
| [RelicVault](../../../../../../main/java/org/dragonrider/core/RelicVault.java) | `CoreRelicVaultTestSupport`, `InMemoryRelicVaultTest`, `JdbcFeatureDataSourceTest`, `RelicLedgerCoreTest`, `RelicLedgerPrefixTest`, `RelicLedgerXmlTest` |
| [ToggleDoctrine](../../../../../../main/java/org/dragonrider/core/ToggleDoctrine.java) | `CoreRelicVaultTestSupport` |
| [FeatureAccessException](../../../../../../main/java/org/dragonrider/exception/FeatureAccessException.java) | `JdbcFeatureDataSourceTest`, `RelicLedgerErrorTest`, `RelicLedgerTestInvalidData` |
| [FeatureAlreadyExistException](../../../../../../main/java/org/dragonrider/exception/FeatureAlreadyExistException.java) | `CoreRelicVaultTestSupport` |
| [FeatureNotFoundException](../../../../../../main/java/org/dragonrider/exception/FeatureNotFoundException.java) | `CoreRelicVaultTestSupport`, `RelicLedgerCoreTest` |
| [GroupNotFoundException](../../../../../../main/java/org/dragonrider/exception/GroupNotFoundException.java) | `CoreRelicVaultTestSupport`, `RelicLedgerCoreTest` |
| [EstateScroll](../../../../../../main/java/org/dragonrider/property/EstateScroll.java) | `CoreRelicVaultTestSupport`, `RelicLedgerErrorTest`, `RelicLedgerSchemaTest` |
| [Property](../../../../../../main/java/org/dragonrider/property/Property.java) | `RelicLedgerErrorTest`, `RelicLedgerSchemaTest` |
| [PropertyInt](../../../../../../main/java/org/dragonrider/property/PropertyInt.java) | `CoreRelicVaultTestSupport` |
| [InMemoryRelicVault](../../../../../../main/java/org/dragonrider/store/InMemoryRelicVault.java) | `InMemoryRelicVaultTest` |
| [JdbcQueryBuilder](../../../../../../main/java/org/dragonrider/store/JdbcQueryBuilder.java) | `RelicLedgerCoreTest`, `RelicLedgerPrefixTest`, `RelicLedgerSchemaTest` |
| [JdbcStoreConstants](../../../../../../main/java/org/dragonrider/store/JdbcStoreConstants.java) | `RelicLedgerErrorTest` |
| [RelicLedger](../../../../../../main/java/org/dragonrider/store/RelicLedger.java) | `JdbcFeatureDataSourceTest`, `RelicLedgerCoreTest`, `RelicLedgerErrorTest`, `RelicLedgerPrefixTest`, `RelicLedgerSchemaTest`, `RelicLedgerTestInvalidData`, `RelicLedgerXmlTest` |
| [PonderationStrategy](../../../../../../main/java/org/dragonrider/strategy/PonderationStrategy.java) | `CoreRelicVaultTestSupport`, `InMemoryRelicVaultTest`, `RelicLedgerSchemaTest` |
| [JdbcUtils](../../../../../../main/java/org/dragonrider/utils/JdbcUtils.java) | `JdbcFeatureDataSourceTest`, `RelicLedgerErrorTest`, `RelicLedgerSchemaTest` |

Additional local dependencies are visible in the Java import lists.
