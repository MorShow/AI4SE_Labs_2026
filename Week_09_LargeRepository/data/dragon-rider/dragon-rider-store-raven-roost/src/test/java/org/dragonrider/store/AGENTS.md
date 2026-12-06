<!-- Hierarchical repository guide. Keep paths and responsibilities aligned with the source. -->
# Agent guide: dragon-rider/dragon-rider-store-raven-roost/src/test/java/org/dragonrider/store

Test package for feature/property store operations, shared adapter contracts, schema setup, and error handling in dragon-rider-store-raven-roost.

Parent context: [../AGENTS.md](../AGENTS.md). Owning module: [dragon-rider-store-raven-roost](../../../../../../AGENTS.md). Project overview: [architecture/build guide](../../../../../../../AGENTS.md).

This is a leaf directory; there are no child directories in the inspected snapshot.

## Direct files

| File | Responsibility and useful details |
| --- | --- |
| [PropertyStoreRavenRoostTest.java](PropertyStoreRavenRoostTest.java) | JUnit test class with 9 local @Test methods. Declaration: `public class PropertyStoreRavenRoostTest extends PropertyStoreTestSupport`. Methods: `initPropertyStore`, `initWithConfig`, `initWithXmlFile`, `testInvalidXmlConfigFile`, `testCacheWrapper`, `testCacheWrapperObject`, `addPropertyOKDate`, `readOKFixed`, `updateOK`, `addPropertyOKsimple`. Empty or null-only bodies include `readOKFixed`; inspect whether they are intentional no-ops or unfinished operations. |
| [RelicVaultRavenRoostTest.java](RelicVaultRavenRoostTest.java) | JUnit test class with 3 local @Test methods. Declaration: `public class RelicVaultRavenRoostTest extends RelicVaultTestSupport`. Methods: `initStore`, `cleanStore`, `initWithConfig`, `initWithXmlFile`, `testConstants`. |

## Change guidance

- Reuse the module test setup and shared contract superclasses; inspect inherited tests as well as local @Test methods.
- Keep referenced XML, SQL, properties, or backend fixtures aligned with test initialization. Integration naming and lifecycle are described in the module/project guides.

## Related project types imported here

| Type | Local consumers |
| --- | --- |
| [Feature](../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/core/Feature.java) | `RelicVaultRavenRoostTest` |
| [RelicVault](../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/core/RelicVault.java) | `RelicVaultRavenRoostTest` |
| [PropertyDate](../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/property/PropertyDate.java) | `PropertyStoreRavenRoostTest` |
| [PropertyLogLevel](../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/property/PropertyLogLevel.java) | `PropertyStoreRavenRoostTest` |
| [PropertyStore](../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/property/store/PropertyStore.java) | `PropertyStoreRavenRoostTest` |
| [DRAGONRIDERRavenRoostConstants](../../../../../main/java/org/dragonrider/ravenroost/DRAGONRIDERRavenRoostConstants.java) | `RelicVaultRavenRoostTest` |
| [DragonRiderRavenRoostWrapper](../../../../../main/java/org/dragonrider/ravenroost/DragonRiderRavenRoostWrapper.java) | `PropertyStoreRavenRoostTest` |
| [PropertyStoreTestSupport](../../../../../../../dragon-rider-test/src/main/java/org/dragonrider/test/propertystore/PropertyStoreTestSupport.java) | `PropertyStoreRavenRoostTest` |
| [RelicVaultTestSupport](../../../../../../../dragon-rider-test/src/main/java/org/dragonrider/test/store/RelicVaultTestSupport.java) | `RelicVaultRavenRoostTest` |
