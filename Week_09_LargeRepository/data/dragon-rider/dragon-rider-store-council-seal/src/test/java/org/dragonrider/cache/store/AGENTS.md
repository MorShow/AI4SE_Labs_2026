<!-- Hierarchical repository guide. Keep paths and responsibilities aligned with the source. -->
# Agent guide: dragon-rider/dragon-rider-store-council-seal/src/test/java/org/dragonrider/cache/store

Test package for feature/property store operations, shared adapter contracts, schema setup, and error handling in dragon-rider-store-council-seal.

Parent context: [../AGENTS.md](../AGENTS.md). Owning module: [dragon-rider-store-council-seal](../../../../../../../AGENTS.md). Project overview: [architecture/build guide](../../../../../../../../AGENTS.md).

## Immediate subdirectories

| Child guide | Responsibility | Original files below |
| --- | --- | ---: |
| [it/](it/AGENTS.md) | Test package for HTTP or backend integration scenarios and their application fixtures in dragon-rider-store-council-seal. | 2 |

## Direct files

| File | Responsibility and useful details |
| --- | --- |
| [PropertyStoreCouncilSealEmbeddedTest.java](PropertyStoreCouncilSealEmbeddedTest.java) | Test subclass or test support; inherited coverage may come from its superclass. Declaration: `public class PropertyStoreCouncilSealEmbeddedTest extends PropertyStoreTestSupport`. Methods: `cleanup`, `initPropertyStore`. 3 distinct public/protected method names in total. |
| [RelicVaultCouncilSealEmbeddedTest.java](RelicVaultCouncilSealEmbeddedTest.java) | Test subclass or test support; inherited coverage may come from its superclass. Declaration: `public class RelicVaultCouncilSealEmbeddedTest extends RelicVaultTestSupport`. Methods: `cleanup`, `initStore`. 3 distinct public/protected method names in total. |

## Change guidance

- Reuse the module test setup and shared contract superclasses; inspect inherited tests as well as local @Test methods.
- Keep referenced XML, SQL, properties, or backend fixtures aligned with test initialization. Integration naming and lifecycle are described in the module/project guides.

## Related project types imported here

| Type | Local consumers |
| --- | --- |
| [RelicVault](../../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/core/RelicVault.java) | `RelicVaultCouncilSealEmbeddedTest` |
| [PropertyStore](../../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/property/store/PropertyStore.java) | `PropertyStoreCouncilSealEmbeddedTest` |
| [CouncilSealConnection](../../../../../../main/java/org/dragonrider/councilseal/CouncilSealConnection.java) | `PropertyStoreCouncilSealEmbeddedTest`, `RelicVaultCouncilSealEmbeddedTest` |
| [PropertyStoreCouncilSeal](../../../../../../main/java/org/dragonrider/councilseal/store/PropertyStoreCouncilSeal.java) | `PropertyStoreCouncilSealEmbeddedTest` |
| [RelicVaultCouncilSeal](../../../../../../main/java/org/dragonrider/councilseal/store/RelicVaultCouncilSeal.java) | `RelicVaultCouncilSealEmbeddedTest` |
| [PropertyStoreTestSupport](../../../../../../../../dragon-rider-test/src/main/java/org/dragonrider/test/propertystore/PropertyStoreTestSupport.java) | `PropertyStoreCouncilSealEmbeddedTest` |
| [RelicVaultTestSupport](../../../../../../../../dragon-rider-test/src/main/java/org/dragonrider/test/store/RelicVaultTestSupport.java) | `RelicVaultCouncilSealEmbeddedTest` |
