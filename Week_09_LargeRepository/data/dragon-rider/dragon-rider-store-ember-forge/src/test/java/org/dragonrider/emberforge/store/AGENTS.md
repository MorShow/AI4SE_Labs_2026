<!-- Hierarchical repository guide. Keep paths and responsibilities aligned with the source. -->
# Agent guide: dragon-rider/dragon-rider-store-ember-forge/src/test/java/org/dragonrider/emberforge/store

Test package for feature/property store operations, shared adapter contracts, schema setup, and error handling in dragon-rider-store-ember-forge.

Parent context: [../AGENTS.md](../AGENTS.md). Owning module: [dragon-rider-store-ember-forge](../../../../../../../AGENTS.md). Project overview: [architecture/build guide](../../../../../../../../AGENTS.md).

This is a leaf directory; there are no child directories in the inspected snapshot.

## Direct files

| File | Responsibility and useful details |
| --- | --- |
| [PropertyStoreEmberForgeTest.java](PropertyStoreEmberForgeTest.java) | Test subclass or test support; inherited coverage may come from its superclass. Declaration: `public class PropertyStoreEmberForgeTest extends PropertyStoreTestSupport`. Methods: `startEmberForge`, `initPropertyStore`, `stopEmberForge`. |
| [RelicVaultEmberForgeTest.java](RelicVaultEmberForgeTest.java) | Test subclass or test support; inherited coverage may come from its superclass. Declaration: `public class RelicVaultEmberForgeTest extends RelicVaultTestSupport`. Methods: `startEmberForge`, `initStore`, `stopEmberForge`. |

## Change guidance

- Reuse the module test setup and shared contract superclasses; inspect inherited tests as well as local @Test methods.
- Keep referenced XML, SQL, properties, or backend fixtures aligned with test initialization. Integration naming and lifecycle are described in the module/project guides.

## Related project types imported here

| Type | Local consumers |
| --- | --- |
| [RelicVault](../../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/core/RelicVault.java) | `RelicVaultEmberForgeTest` |
| [PropertyStore](../../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/property/store/PropertyStore.java) | `PropertyStoreEmberForgeTest` |
| [RelicVaultEmberForge](../../../../../../main/java/org/dragonrider/emberforge/store/RelicVaultEmberForge.java) | `RelicVaultEmberForgeTest` |
| [PropertyStoreRuneCoffer](../../../../../../../../dragon-rider-store-rune-coffer/src/main/java/org/dragonrider/store/PropertyStoreRuneCoffer.java) | `PropertyStoreEmberForgeTest` |
| [RelicVaultRuneCoffer](../../../../../../../../dragon-rider-store-rune-coffer/src/main/java/org/dragonrider/store/RelicVaultRuneCoffer.java) | `RelicVaultEmberForgeTest` |
| [PropertyStoreTestSupport](../../../../../../../../dragon-rider-test/src/main/java/org/dragonrider/test/propertystore/PropertyStoreTestSupport.java) | `PropertyStoreEmberForgeTest` |
| [RelicVaultTestSupport](../../../../../../../../dragon-rider-test/src/main/java/org/dragonrider/test/store/RelicVaultTestSupport.java) | `RelicVaultEmberForgeTest` |
