<!-- Hierarchical repository guide. Keep paths and responsibilities aligned with the source. -->
# Agent guide: dragon-rider/dragon-rider-rune-ward/src/test/java/org/dragonrider

Test package and support fixtures for spring AOP integration for feature-based method delegation, annotation injection, XML namespace parsing, and property placeholders.

Parent context: [../AGENTS.md](../AGENTS.md). Owning module: [dragon-rider-rune-ward](../../../../../AGENTS.md). Project overview: [architecture/build guide](../../../../../../AGENTS.md).

## Immediate subdirectories

| Child guide | Responsibility | Original files below |
| --- | --- | ---: |
| [placeholder/](placeholder/AGENTS.md) | Test package for property placeholder resolution in Spring bean definitions in dragon-rider-rune-ward. | 3 |
| [runeward/](runeward/AGENTS.md) | Test package and support fixtures for spring AOP integration for feature-based method delegation, annotation injection, XML namespace parsing, and property placeholders. | 45 |

There are no direct source/resource files here; implementation files are in the child directories listed above.

## Change guidance

- Reuse the module test setup and shared contract superclasses; inspect inherited tests as well as local @Test methods.
- Keep referenced XML, SQL, properties, or backend fixtures aligned with test initialization. Integration naming and lifecycle are described in the module/project guides.
