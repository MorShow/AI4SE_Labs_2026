<!-- Hierarchical repository guide. Keep paths and responsibilities aligned with the source. -->
# Agent guide: dragon-rider/dragon-rider-rune-ward/src/test/java

Java test source namespace for dragon-rider-rune-ward; descend to the package guides for individual suites and fixtures.

Parent context: [../AGENTS.md](../AGENTS.md). Owning module: [dragon-rider-rune-ward](../../../AGENTS.md). Project overview: [architecture/build guide](../../../../AGENTS.md).

## Immediate subdirectories

| Child guide | Responsibility | Original files below |
| --- | --- | ---: |
| [META-INF/](META-INF/AGENTS.md) | Java test source namespace for dragon-rider-rune-ward; descend to the package guides for individual suites and fixtures. | 1 |
| [org/](org/AGENTS.md) | Java test source namespace for dragon-rider-rune-ward; descend to the package guides for individual suites and fixtures. | 48 |

There are no direct source/resource files here; implementation files are in the child directories listed above.

## Change guidance

- Reuse the module test setup and shared contract superclasses; inspect inherited tests as well as local @Test methods.
- Keep referenced XML, SQL, properties, or backend fixtures aligned with test initialization. Integration naming and lifecycle are described in the module/project guides.
