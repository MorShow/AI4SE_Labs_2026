<!-- Hierarchical repository guide. Keep paths and responsibilities aligned with the source. -->
# Agent guide: dragon-rider/dragon-rider-store-raven-roost/src/test/java/org/dragonrider/terracotta/it

Test package for HTTP or backend integration scenarios and their application fixtures in dragon-rider-store-raven-roost.

Parent context: [../AGENTS.md](../AGENTS.md). Owning module: [dragon-rider-store-raven-roost](../../../../../../../AGENTS.md). Project overview: [architecture/build guide](../../../../../../../../AGENTS.md).

This is a leaf directory; there are no child directories in the inspected snapshot.

## Direct files

| File | Responsibility and useful details |
| --- | --- |
| [RelicVaultTerracottaTestIT.java](RelicVaultTerracottaTestIT.java) | Test subclass or test support; inherited coverage may come from its superclass. Declaration: `public class RelicVaultTerracottaTestIT extends RelicVaultTestSupport`. Methods: `initStore`, `cleanStore`. |

## Change guidance

- Reuse the module test setup and shared contract superclasses; inspect inherited tests as well as local @Test methods.
- Keep referenced XML, SQL, properties, or backend fixtures aligned with test initialization. Integration naming and lifecycle are described in the module/project guides.

## Related project types imported here

| Type | Local consumers |
| --- | --- |
| [Feature](../../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/core/Feature.java) | `RelicVaultTerracottaTestIT` |
| [RelicVault](../../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/core/RelicVault.java) | `RelicVaultTerracottaTestIT` |
| [DragonRiderRavenRoostWrapper](../../../../../../main/java/org/dragonrider/ravenroost/DragonRiderRavenRoostWrapper.java) | `RelicVaultTerracottaTestIT` |
| [RelicVaultRavenRoost](../../../../../../main/java/org/dragonrider/store/RelicVaultRavenRoost.java) | `RelicVaultTerracottaTestIT` |
| [RelicVaultTestSupport](../../../../../../../../dragon-rider-test/src/main/java/org/dragonrider/test/store/RelicVaultTestSupport.java) | `RelicVaultTerracottaTestIT` |
