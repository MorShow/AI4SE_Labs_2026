<!-- Hierarchical repository guide. Keep paths and responsibilities aligned with the source. -->
# Agent guide: dragon-rider/dragon-rider-store-titan-vault/src/test/java/org

Java test source namespace for dragon-rider-store-titan-vault; descend to the package guides for individual suites and fixtures.

Parent context: [../AGENTS.md](../AGENTS.md). Owning module: [dragon-rider-store-titan-vault](../../../../AGENTS.md). Project overview: [architecture/build guide](../../../../../AGENTS.md).

## Immediate subdirectories

| Child guide | Responsibility | Original files below |
| --- | --- | ---: |
| [dragonrider/](dragonrider/AGENTS.md) | Test package and support fixtures for couchbase feature/property stores, connection and JSON document mapping; its event class is a view-query example rather than an EventRepository implementation. | 2 |

There are no direct source/resource files here; implementation files are in the child directories listed above.

## Change guidance

- Reuse the module test setup and shared contract superclasses; inspect inherited tests as well as local @Test methods.
- Keep referenced XML, SQL, properties, or backend fixtures aligned with test initialization. Integration naming and lifecycle are described in the module/project guides.
