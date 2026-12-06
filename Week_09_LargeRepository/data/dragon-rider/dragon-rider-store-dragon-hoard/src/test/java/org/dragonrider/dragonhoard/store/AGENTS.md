<!-- Hierarchical repository guide. Keep paths and responsibilities aligned with the source. -->
# Agent guide: dragon-rider/dragon-rider-store-dragon-hoard/src/test/java/org/dragonrider/dragonhoard/store

Test package for feature/property store operations, shared adapter contracts, schema setup, and error handling in dragon-rider-store-dragon-hoard.

Parent context: [../AGENTS.md](../AGENTS.md). Owning module: [dragon-rider-store-dragon-hoard](../../../../../../../AGENTS.md). Project overview: [architecture/build guide](../../../../../../../../AGENTS.md).

This is a leaf directory; there are no child directories in the inspected snapshot.

## Direct files

| File | Responsibility and useful details |
| --- | --- |
| [EventStoreDragonHoardTest.java](EventStoreDragonHoardTest.java) | Test subclass or test support; inherited coverage may come from its superclass. Declaration: `public class EventStoreDragonHoardTest`. No locally declared members; behavior may be inherited or annotation-based. |
| [PropertyStoreDragonHoardTest.java](PropertyStoreDragonHoardTest.java) | Test subclass or test support; inherited coverage may come from its superclass. Declaration: `public class PropertyStoreDragonHoardTest`. Methods: `initPropertyStore`. Empty or null-only bodies include `initPropertyStore`; inspect whether they are intentional no-ops or unfinished operations. |
| [RelicVaultDragonHoardTest.java](RelicVaultDragonHoardTest.java) | Test subclass or test support; inherited coverage may come from its superclass. Declaration: `public class RelicVaultDragonHoardTest`. No locally declared members; behavior may be inherited or annotation-based. |

## Change guidance

- Reuse the module test setup and shared contract superclasses; inspect inherited tests as well as local @Test methods.
- Keep referenced XML, SQL, properties, or backend fixtures aligned with test initialization. Integration naming and lifecycle are described in the module/project guides.

## Related project types imported here

| Type | Local consumers |
| --- | --- |
| [PropertyStore](../../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/property/store/PropertyStore.java) | `PropertyStoreDragonHoardTest` |
