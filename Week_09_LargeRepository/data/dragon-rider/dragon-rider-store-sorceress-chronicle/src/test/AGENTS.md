<!-- Hierarchical repository guide. Keep paths and responsibilities aligned with the source. -->
# Agent guide: dragon-rider/dragon-rider-store-sorceress-chronicle/src/test

Test source and fixture root for dragon-rider-store-sorceress-chronicle.

Parent context: [../AGENTS.md](../AGENTS.md). Owning module: [dragon-rider-store-sorceress-chronicle](../../AGENTS.md). Project overview: [architecture/build guide](../../../AGENTS.md).

## Immediate subdirectories

| Child guide | Responsibility | Original files below |
| --- | --- | ---: |
| [java/](java/AGENTS.md) | Java test source namespace for dragon-rider-store-sorceress-chronicle; descend to the package guides for individual suites and fixtures. | 1 |
| [resources/](resources/AGENTS.md) | Test classpath fixtures for dragon-rider-store-sorceress-chronicle: configuration, datasets, and any local backend/schema setup used by its Java tests. | 2 |

There are no direct source/resource files here; implementation files are in the child directories listed above.

## Change guidance

- Reuse the module test setup and shared contract superclasses; inspect inherited tests as well as local @Test methods.
- Keep referenced XML, SQL, properties, or backend fixtures aligned with test initialization. Integration naming and lifecycle are described in the module/project guides.
