<!-- Hierarchical repository guide. Keep paths and responsibilities aligned with the source. -->
# Agent guide: dragon-rider/dragon-rider-store-wyvern-spring/src/test/java/org/dragonrider

Test package and support fixtures for elasticsearch/Jest connection and query support, Gson converters, and feature/property/event stores.

Parent context: [../AGENTS.md](../AGENTS.md). Owning module: [dragon-rider-store-wyvern-spring](../../../../../AGENTS.md). Project overview: [architecture/build guide](../../../../../../AGENTS.md).

## Immediate subdirectories

| Child guide | Responsibility | Original files below |
| --- | --- | ---: |
| [wyvernspring/](wyvernspring/AGENTS.md) | Test package and support fixtures for elasticsearch/Jest connection and query support, Gson converters, and feature/property/event stores. | 5 |

There are no direct source/resource files here; implementation files are in the child directories listed above.

## Change guidance

- Reuse the module test setup and shared contract superclasses; inspect inherited tests as well as local @Test methods.
- Keep referenced XML, SQL, properties, or backend fixtures aligned with test initialization. Integration naming and lifecycle are described in the module/project guides.
