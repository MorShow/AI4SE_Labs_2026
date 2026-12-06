<!-- Hierarchical repository guide. Keep paths and responsibilities aligned with the source. -->
# Agent guide: dragon-rider/dragon-rider-store-council-seal/src/test/java/org/dragonrider/cache

Test package for cache lookup, invalidation, TTL behavior, provider contracts, and optional polling in dragon-rider-store-council-seal.

Parent context: [../AGENTS.md](../AGENTS.md). Owning module: [dragon-rider-store-council-seal](../../../../../../AGENTS.md). Project overview: [architecture/build guide](../../../../../../../AGENTS.md).

## Immediate subdirectories

| Child guide | Responsibility | Original files below |
| --- | --- | ---: |
| [store/](store/AGENTS.md) | Test package for feature/property store operations, shared adapter contracts, schema setup, and error handling in dragon-rider-store-council-seal. | 4 |

There are no direct source/resource files here; implementation files are in the child directories listed above.

## Change guidance

- Reuse the module test setup and shared contract superclasses; inspect inherited tests as well as local @Test methods.
- Keep referenced XML, SQL, properties, or backend fixtures aligned with test initialization. Integration naming and lifecycle are described in the module/project guides.
