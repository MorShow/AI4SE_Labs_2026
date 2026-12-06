<!-- Hierarchical repository guide. Keep paths and responsibilities aligned with the source. -->
# Agent guide: dragon-rider/dragon-rider-store-storm-forge/src/test/java/org/dragonrider/stormforge/store

Test package for feature/property store operations, shared adapter contracts, schema setup, and error handling in dragon-rider-store-storm-forge.

Parent context: [../AGENTS.md](../AGENTS.md). Owning module: [dragon-rider-store-storm-forge](../../../../../../../AGENTS.md). Project overview: [architecture/build guide](../../../../../../../../AGENTS.md).

This is a leaf directory; there are no child directories in the inspected snapshot.

## Direct files

| File | Responsibility and useful details |
| --- | --- |
| [PropertyStoreStormForgeTest.java](PropertyStoreStormForgeTest.java) | Test subclass or test support; inherited coverage may come from its superclass. Declaration: `public class PropertyStoreStormForgeTest extends PropertyStoreTestSupport`. Methods: `initPropertyStore`. 2 distinct public/protected method names in total. |
| [RelicVaultStormForgeTest.java](RelicVaultStormForgeTest.java) | Test subclass or test support; inherited coverage may come from its superclass. Declaration: `public class RelicVaultStormForgeTest extends RelicVaultTestSupport`. Methods: `initStore`. 2 distinct public/protected method names in total. |

## Change guidance

- Reuse the module test setup and shared contract superclasses; inspect inherited tests as well as local @Test methods.
- Keep referenced XML, SQL, properties, or backend fixtures aligned with test initialization. Integration naming and lifecycle are described in the module/project guides.

## Related project types imported here

| Type | Local consumers |
| --- | --- |
| [RelicVault](../../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/core/RelicVault.java) | `RelicVaultStormForgeTest` |
| [PropertyStore](../../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/property/store/PropertyStore.java) | `PropertyStoreStormForgeTest` |
| [RelicVaultRuneCoffer](../../../../../../../../dragon-rider-store-rune-coffer/src/main/java/org/dragonrider/store/RelicVaultRuneCoffer.java) | `RelicVaultStormForgeTest` |
| [PropertyStoreTestSupport](../../../../../../../../dragon-rider-test/src/main/java/org/dragonrider/test/propertystore/PropertyStoreTestSupport.java) | `PropertyStoreStormForgeTest` |
| [RelicVaultTestSupport](../../../../../../../../dragon-rider-test/src/main/java/org/dragonrider/test/store/RelicVaultTestSupport.java) | `RelicVaultStormForgeTest` |
