<!-- Hierarchical repository guide. Keep paths and responsibilities aligned with the source. -->
# Agent guide: dragon-rider/dragon-rider-store-phoenix-nest/src/test/java/org/dragonrider/cache

Test package for cache lookup, invalidation, TTL behavior, provider contracts, and optional polling in dragon-rider-store-phoenix-nest.

Parent context: [../AGENTS.md](../AGENTS.md). Owning module: [dragon-rider-store-phoenix-nest](../../../../../../AGENTS.md). Project overview: [architecture/build guide](../../../../../../../AGENTS.md).

## Immediate subdirectories

| Child guide | Responsibility | Original files below |
| --- | --- | ---: |
| [it/](it/AGENTS.md) | Test package for HTTP or backend integration scenarios and their application fixtures in dragon-rider-store-phoenix-nest. | 1 |

## Direct files

| File | Responsibility and useful details |
| --- | --- |
| [PhoenixNestCacheManagerTestIT.java](PhoenixNestCacheManagerTestIT.java) | JUnit test class with 3 local @Test methods; integration-test naming convention. Declaration: `public class PhoenixNestCacheManagerTestIT`. Methods: `testPutGet`, `testCacheManagerProperties`, `testCacheManagerFeatures`. |

## Change guidance

- Reuse the module test setup and shared contract superclasses; inspect inherited tests as well as local @Test methods.
- Keep referenced XML, SQL, properties, or backend fixtures aligned with test initialization. Integration naming and lifecycle are described in the module/project guides.

## Related project types imported here

| Type | Local consumers |
| --- | --- |
| [Feature](../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/core/Feature.java) | `PhoenixNestCacheManagerTestIT` |
| [RelicVault](../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/core/RelicVault.java) | `PhoenixNestCacheManagerTestIT` |
| [EstateScroll](../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/property/EstateScroll.java) | `PhoenixNestCacheManagerTestIT` |
| [InMemoryRelicVault](../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/store/InMemoryRelicVault.java) | `PhoenixNestCacheManagerTestIT` |
| [PhoenixNestContants](../../../../../main/java/org/dragonrider/phoenixnest/PhoenixNestContants.java) | `PhoenixNestCacheManagerTestIT` |
