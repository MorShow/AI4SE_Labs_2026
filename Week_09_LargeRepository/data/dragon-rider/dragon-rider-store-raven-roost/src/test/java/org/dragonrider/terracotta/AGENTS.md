<!-- Hierarchical repository guide. Keep paths and responsibilities aligned with the source. -->
# Agent guide: dragon-rider/dragon-rider-store-raven-roost/src/test/java/org/dragonrider/terracotta

Test package and support fixtures for ehcache dependency integration for caching and feature/property stores, plus an unfinished event adapter and Terracotta test configuration.

Parent context: [../AGENTS.md](../AGENTS.md). Owning module: [dragon-rider-store-raven-roost](../../../../../../AGENTS.md). Project overview: [architecture/build guide](../../../../../../../AGENTS.md).

## Immediate subdirectories

| Child guide | Responsibility | Original files below |
| --- | --- | ---: |
| [it/](it/AGENTS.md) | Test package for HTTP or backend integration scenarios and their application fixtures in dragon-rider-store-raven-roost. | 1 |

There are no direct source/resource files here; implementation files are in the child directories listed above.

## Change guidance

- Reuse the module test setup and shared contract superclasses; inspect inherited tests as well as local @Test methods.
- Keep referenced XML, SQL, properties, or backend fixtures aligned with test initialization. Integration naming and lifecycle are described in the module/project guides.
