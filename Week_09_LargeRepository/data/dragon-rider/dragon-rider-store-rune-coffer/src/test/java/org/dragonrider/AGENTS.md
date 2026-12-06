<!-- Hierarchical repository guide. Keep paths and responsibilities aligned with the source. -->
# Agent guide: dragon-rider/dragon-rider-store-rune-coffer/src/test/java/org/dragonrider

Test package and support fixtures for jSR-107/JCache cache-manager abstraction and feature/property stores reused by the Ignite and Hazelcast integrations.

Parent context: [../AGENTS.md](../AGENTS.md). Owning module: [dragon-rider-store-rune-coffer](../../../../../AGENTS.md). Project overview: [architecture/build guide](../../../../../../AGENTS.md).

## Immediate subdirectories

| Child guide | Responsibility | Original files below |
| --- | --- | ---: |
| [cache/](cache/AGENTS.md) | Test package for cache lookup, invalidation, TTL behavior, provider contracts, and optional polling in dragon-rider-store-rune-coffer. | 4 |
| [propertystore/](propertystore/AGENTS.md) | Test package and support fixtures for jSR-107/JCache cache-manager abstraction and feature/property stores reused by the Ignite and Hazelcast integrations. | 2 |

There are no direct source/resource files here; implementation files are in the child directories listed above.

## Change guidance

- Reuse the module test setup and shared contract superclasses; inspect inherited tests as well as local @Test methods.
- Keep referenced XML, SQL, properties, or backend fixtures aligned with test initialization. Integration naming and lifecycle are described in the module/project guides.
