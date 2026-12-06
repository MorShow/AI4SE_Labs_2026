<!-- Hierarchical repository guide. Keep paths and responsibilities aligned with the source. -->
# Agent guide: dragon-rider/dragon-rider-store-phoenix-nest/src/test/java/org/dragonrider/store/it

Test package for HTTP or backend integration scenarios and their application fixtures in dragon-rider-store-phoenix-nest.

Parent context: [../AGENTS.md](../AGENTS.md). Owning module: [dragon-rider-store-phoenix-nest](../../../../../../../AGENTS.md). Project overview: [architecture/build guide](../../../../../../../../AGENTS.md).

This is a leaf directory; there are no child directories in the inspected snapshot.

## Direct files

| File | Responsibility and useful details |
| --- | --- |
| [EventRepositoryTestIT.java](EventRepositoryTestIT.java) | Test subclass or test support; inherited coverage may come from its superclass. Declaration: `public class EventRepositoryTestIT`. No locally declared members; behavior may be inherited or annotation-based. |
| [PropertyStorePhoenixNestTestIT.java](PropertyStorePhoenixNestTestIT.java) | Test subclass or test support; inherited coverage may come from its superclass. Declaration: `public class PropertyStorePhoenixNestTestIT extends PropertyStoreTestSupport`. Methods: `initPropertyStore`, `cleanStore`. |
| [RelicVaultPhoenixNestTestIT.java](RelicVaultPhoenixNestTestIT.java) | Test subclass or test support; inherited coverage may come from its superclass. Declaration: `public class RelicVaultPhoenixNestTestIT extends RelicVaultTestSupport`. Methods: `initStore`, `cleanStore`. |

## Change guidance

- Reuse the module test setup and shared contract superclasses; inspect inherited tests as well as local @Test methods.
- Keep referenced XML, SQL, properties, or backend fixtures aligned with test initialization. Integration naming and lifecycle are described in the module/project guides.

## Related project types imported here

| Type | Local consumers |
| --- | --- |
| [Feature](../../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/core/Feature.java) | `RelicVaultPhoenixNestTestIT` |
| [RelicVault](../../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/core/RelicVault.java) | `RelicVaultPhoenixNestTestIT` |
| [Property](../../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/property/Property.java) | `PropertyStorePhoenixNestTestIT` |
| [PropertyStore](../../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/property/store/PropertyStore.java) | `PropertyStorePhoenixNestTestIT` |
| [PropertyStorePhoenixNest](../../../../../../main/java/org/dragonrider/store/PropertyStorePhoenixNest.java) | `PropertyStorePhoenixNestTestIT` |
| [RelicVaultPhoenixNest](../../../../../../main/java/org/dragonrider/store/RelicVaultPhoenixNest.java) | `RelicVaultPhoenixNestTestIT` |
| [PropertyStoreTestSupport](../../../../../../../../dragon-rider-test/src/main/java/org/dragonrider/test/propertystore/PropertyStoreTestSupport.java) | `PropertyStorePhoenixNestTestIT` |
| [RelicVaultTestSupport](../../../../../../../../dragon-rider-test/src/main/java/org/dragonrider/test/store/RelicVaultTestSupport.java) | `RelicVaultPhoenixNestTestIT` |
