<!-- Hierarchical repository guide. Keep paths and responsibilities aligned with the source. -->
# Agent guide: dragon-rider/dragon-rider-store-storm-forge/src/test/java/org/dragonrider/stormforge

Test package and support fixtures for hazelcast cache manager and feature/property stores built on the JCache module.

Parent context: [../AGENTS.md](../AGENTS.md). Owning module: [dragon-rider-store-storm-forge](../../../../../../AGENTS.md). Project overview: [architecture/build guide](../../../../../../../AGENTS.md).

## Immediate subdirectories

| Child guide | Responsibility | Original files below |
| --- | --- | ---: |
| [store/](store/AGENTS.md) | Test package for feature/property store operations, shared adapter contracts, schema setup, and error handling in dragon-rider-store-storm-forge. | 2 |

## Direct files

| File | Responsibility and useful details |
| --- | --- |
| [CacheManagerStormForgeTest.java](CacheManagerStormForgeTest.java) | Test subclass or test support; inherited coverage may come from its superclass. Declaration: `public class CacheManagerStormForgeTest extends AbstractCacheManagerJUnitTest`. Methods: `setupStormForge`, `getCacheManager`. |

## Change guidance

- Reuse the module test setup and shared contract superclasses; inspect inherited tests as well as local @Test methods.
- Keep referenced XML, SQL, properties, or backend fixtures aligned with test initialization. Integration naming and lifecycle are described in the module/project guides.

## Related project types imported here

| Type | Local consumers |
| --- | --- |
| [DRAGONRIDERCacheManager](../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/cache/DRAGONRIDERCacheManager.java) | `CacheManagerStormForgeTest` |
| [AbstractCacheManagerJUnitTest](../../../../../../../dragon-rider-test/src/main/java/org/dragonrider/test/cache/AbstractCacheManagerJUnitTest.java) | `CacheManagerStormForgeTest` |
