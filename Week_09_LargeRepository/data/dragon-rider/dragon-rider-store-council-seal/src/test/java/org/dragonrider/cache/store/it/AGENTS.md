<!-- Hierarchical repository guide. Keep paths and responsibilities aligned with the source. -->
# Agent guide: dragon-rider/dragon-rider-store-council-seal/src/test/java/org/dragonrider/cache/store/it

Test package for HTTP or backend integration scenarios and their application fixtures in dragon-rider-store-council-seal.

Parent context: [../AGENTS.md](../AGENTS.md). Owning module: [dragon-rider-store-council-seal](../../../../../../../../AGENTS.md). Project overview: [architecture/build guide](../../../../../../../../../AGENTS.md).

This is a leaf directory; there are no child directories in the inspected snapshot.

## Direct files

| File | Responsibility and useful details |
| --- | --- |
| [PropertyStoreCouncilSealTestIT.java](PropertyStoreCouncilSealTestIT.java) | Test subclass or test support; inherited coverage may come from its superclass. Declaration: `public class PropertyStoreCouncilSealTestIT extends PropertyStoreTestSupport`. Methods: `initPropertyStore`. |
| [RelicVaultCouncilSealTestIT.java](RelicVaultCouncilSealTestIT.java) | Test subclass or test support; inherited coverage may come from its superclass. Declaration: `public class RelicVaultCouncilSealTestIT extends RelicVaultTestSupport`. Methods: `initStore`. |

## Change guidance

- Reuse the module test setup and shared contract superclasses; inspect inherited tests as well as local @Test methods.
- Keep referenced XML, SQL, properties, or backend fixtures aligned with test initialization. Integration naming and lifecycle are described in the module/project guides.

## Related project types imported here

| Type | Local consumers |
| --- | --- |
| [RelicVault](../../../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/core/RelicVault.java) | `RelicVaultCouncilSealTestIT` |
| [PropertyStore](../../../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/property/store/PropertyStore.java) | `PropertyStoreCouncilSealTestIT` |
| [CouncilSealConnection](../../../../../../../main/java/org/dragonrider/councilseal/CouncilSealConnection.java) | `PropertyStoreCouncilSealTestIT`, `RelicVaultCouncilSealTestIT` |
| [PropertyStoreCouncilSeal](../../../../../../../main/java/org/dragonrider/councilseal/store/PropertyStoreCouncilSeal.java) | `PropertyStoreCouncilSealTestIT` |
| [RelicVaultCouncilSeal](../../../../../../../main/java/org/dragonrider/councilseal/store/RelicVaultCouncilSeal.java) | `RelicVaultCouncilSealTestIT` |
| [PropertyStoreTestSupport](../../../../../../../../../dragon-rider-test/src/main/java/org/dragonrider/test/propertystore/PropertyStoreTestSupport.java) | `PropertyStoreCouncilSealTestIT` |
| [RelicVaultTestSupport](../../../../../../../../../dragon-rider-test/src/main/java/org/dragonrider/test/store/RelicVaultTestSupport.java) | `RelicVaultCouncilSealTestIT` |
