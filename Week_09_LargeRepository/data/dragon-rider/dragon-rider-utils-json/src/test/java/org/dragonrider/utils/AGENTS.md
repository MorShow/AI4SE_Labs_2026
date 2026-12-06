<!-- Hierarchical repository guide. Keep paths and responsibilities aligned with the source. -->
# Agent guide: dragon-rider/dragon-rider-utils-json/src/test/java/org/dragonrider/utils

Test package for shared conversion, validation, I/O, and JDBC helpers in dragon-rider-utils-json.

Parent context: [../AGENTS.md](../AGENTS.md). Owning module: [dragon-rider-utils-json](../../../../../../AGENTS.md). Project overview: [architecture/build guide](../../../../../../../AGENTS.md).

## Immediate subdirectories

| Child guide | Responsibility | Original files below |
| --- | --- | ---: |
| [json/](json/AGENTS.md) | Test package and support fixtures for jackson parsing and serialization for features, properties, and audit events, plus JSON string mappers for storage adapters. | 4 |

There are no direct source/resource files here; implementation files are in the child directories listed above.

## Change guidance

- Reuse the module test setup and shared contract superclasses; inspect inherited tests as well as local @Test methods.
- Keep referenced XML, SQL, properties, or backend fixtures aligned with test initialization. Integration naming and lifecycle are described in the module/project guides.
