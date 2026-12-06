<!-- Hierarchical repository guide. Keep paths and responsibilities aligned with the source. -->
# Agent guide: dragon-rider/dragon-rider-store-ember-forge/src/test/java/org/dragonrider/emberforge

Test package and support fixtures for apache Ignite dependency integration through JCache-compatible provider/manager wrappers and feature/property stores.

Parent context: [../AGENTS.md](../AGENTS.md). Owning module: [dragon-rider-store-ember-forge](../../../../../../AGENTS.md). Project overview: [architecture/build guide](../../../../../../../AGENTS.md).

## Immediate subdirectories

| Child guide | Responsibility | Original files below |
| --- | --- | ---: |
| [store/](store/AGENTS.md) | Test package for feature/property store operations, shared adapter contracts, schema setup, and error handling in dragon-rider-store-ember-forge. | 2 |

## Direct files

| File | Responsibility and useful details |
| --- | --- |
| [CacheManagerEmberForgeTest.java](CacheManagerEmberForgeTest.java) | Test subclass or test support; inherited coverage may come from its superclass. Declaration: `public class CacheManagerEmberForgeTest extends AbstractCacheManagerJUnitTest`. Methods: `startEmberForge`, `stopEmberForge`. 3 distinct public/protected method names in total. |

## Change guidance

- Reuse the module test setup and shared contract superclasses; inspect inherited tests as well as local @Test methods.
- Keep referenced XML, SQL, properties, or backend fixtures aligned with test initialization. Integration naming and lifecycle are described in the module/project guides.

## Related project types imported here

| Type | Local consumers |
| --- | --- |
| [DRAGONRIDERCacheManager](../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/cache/DRAGONRIDERCacheManager.java) | `CacheManagerEmberForgeTest` |
| [AbstractCacheManagerJUnitTest](../../../../../../../dragon-rider-test/src/main/java/org/dragonrider/test/cache/AbstractCacheManagerJUnitTest.java) | `CacheManagerEmberForgeTest` |
