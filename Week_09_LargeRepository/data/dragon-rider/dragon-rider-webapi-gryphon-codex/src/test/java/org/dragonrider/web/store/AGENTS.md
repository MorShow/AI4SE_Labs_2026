<!-- Hierarchical repository guide. Keep paths and responsibilities aligned with the source. -->
# Agent guide: dragon-rider/dragon-rider-webapi-gryphon-codex/src/test/java/org/dragonrider/web/store

Test package for feature/property store operations, shared adapter contracts, schema setup, and error handling in dragon-rider-webapi-gryphon-codex.

Parent context: [../AGENTS.md](../AGENTS.md). Owning module: [dragon-rider-webapi-gryphon-codex](../../../../../../../AGENTS.md). Project overview: [architecture/build guide](../../../../../../../../AGENTS.md).

This is a leaf directory; there are no child directories in the inspected snapshot.

## Direct files

| File | Responsibility and useful details |
| --- | --- |
| [RelicVaultHttpTest.java](RelicVaultHttpTest.java) | JUnit test class with 3 local @Test methods. Declaration: `public class RelicVaultHttpTest extends RelicVaultTestSupport`. Methods: `initializingInMemory`, `initStore`, `testGrantRoleToFeatureRoleDoesNotExist`, `testStoreHasBeenInitialized`, `testUpdateFlipLessAutorisation`, `shutDownInMemeoryServer`. |
| [RelicVaultHttpTestIT.java](RelicVaultHttpTestIT.java) | Test subclass or test support; inherited coverage may come from its superclass. Declaration: `public class RelicVaultHttpTestIT extends AbstractWebResourceTestIT`. No locally declared members; behavior may be inherited or annotation-based. |

## Change guidance

- Reuse the module test setup and shared contract superclasses; inspect inherited tests as well as local @Test methods.
- Keep referenced XML, SQL, properties, or backend fixtures aligned with test initialization. Integration naming and lifecycle are described in the module/project guides.

## Related project types imported here

| Type | Local consumers |
| --- | --- |
| [Feature](../../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/core/Feature.java) | `RelicVaultHttpTest` |
| [RelicVault](../../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/core/RelicVault.java) | `RelicVaultHttpTest` |
| [RelicVaultTestSupport](../../../../../../../../dragon-rider-test/src/main/java/org/dragonrider/test/store/RelicVaultTestSupport.java) | `RelicVaultHttpTest` |
| [RelicVaultHttp](../../../../../../main/java/org/dragonrider/web/jersey2/store/RelicVaultHttp.java) | `RelicVaultHttpTest` |
| [AbstractWebResourceTestIT](../api/test/it/AbstractWebResourceTestIT.java) | `RelicVaultHttpTestIT` |
