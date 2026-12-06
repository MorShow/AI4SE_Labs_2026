<!-- Hierarchical repository guide. Keep paths and responsibilities aligned with the source. -->
# Agent guide: dragon-rider/dragon-rider-store-phoenix-nest/src/test/java/org/dragonrider/cache/it

Test package for HTTP or backend integration scenarios and their application fixtures in dragon-rider-store-phoenix-nest.

Parent context: [../AGENTS.md](../AGENTS.md). Owning module: [dragon-rider-store-phoenix-nest](../../../../../../../AGENTS.md). Project overview: [architecture/build guide](../../../../../../../../AGENTS.md).

This is a leaf directory; there are no child directories in the inspected snapshot.

## Direct files

| File | Responsibility and useful details |
| --- | --- |
| [RelicVaultWithPhoenixNestCacheTestIT.java](RelicVaultWithPhoenixNestCacheTestIT.java) | JUnit test class with 7 local @Test methods; integration-test naming convention. Declaration: `public class RelicVaultWithPhoenixNestCacheTestIT extends RelicVaultTestSupport`. Methods: `initStore`, `testStoreHasBeenInitialized`, `testGrantRoleToFeatureRoleDoesNotExist`, `testReadFullFeature`, `testUpdateFeatureCoreData`, `testEnableGroup`, `testDisableGroup`, `testAddFeatureAlreadyExis`. Empty or null-only bodies include `testReadFullFeature`, `testUpdateFeatureCoreData`; inspect whether they are intentional no-ops or unfinished operations. |

## Change guidance

- Reuse the module test setup and shared contract superclasses; inspect inherited tests as well as local @Test methods.
- Keep referenced XML, SQL, properties, or backend fixtures aligned with test initialization. Integration naming and lifecycle are described in the module/project guides.

## Related project types imported here

| Type | Local consumers |
| --- | --- |
| [DRAGONRIDERCacheManager](../../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/cache/DRAGONRIDERCacheManager.java) | `RelicVaultWithPhoenixNestCacheTestIT` |
| [DragonRiderCacheProxy](../../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/cache/DragonRiderCacheProxy.java) | `RelicVaultWithPhoenixNestCacheTestIT` |
| [Feature](../../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/core/Feature.java) | `RelicVaultWithPhoenixNestCacheTestIT` |
| [RelicVault](../../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/core/RelicVault.java) | `RelicVaultWithPhoenixNestCacheTestIT` |
| [FeatureAlreadyExistException](../../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/exception/FeatureAlreadyExistException.java) | `RelicVaultWithPhoenixNestCacheTestIT` |
| [InMemoryPropertyStore](../../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/property/store/InMemoryPropertyStore.java) | `RelicVaultWithPhoenixNestCacheTestIT` |
| [PropertyStore](../../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/property/store/PropertyStore.java) | `RelicVaultWithPhoenixNestCacheTestIT` |
| [DragonRiderCacheManagerPhoenixNest](../../../../../../main/java/org/dragonrider/cache/DragonRiderCacheManagerPhoenixNest.java) | `RelicVaultWithPhoenixNestCacheTestIT` |
| [RelicVaultTestSupport](../../../../../../../../dragon-rider-test/src/main/java/org/dragonrider/test/store/RelicVaultTestSupport.java) | `RelicVaultWithPhoenixNestCacheTestIT` |
