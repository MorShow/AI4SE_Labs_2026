<!-- Hierarchical repository guide. Keep paths and responsibilities aligned with the source. -->
# Agent guide: dragon-rider/dragon-rider-rune-ward/src/test/java/org/dragonrider/runeward/test

Test package and support fixtures for spring AOP integration for feature-based method delegation, annotation injection, XML namespace parsing, and property placeholders.

Parent context: [../AGENTS.md](../AGENTS.md). Owning module: [dragon-rider-rune-ward](../../../../../../../AGENTS.md). Project overview: [architecture/build guide](../../../../../../../../AGENTS.md).

## Immediate subdirectories

| Child guide | Responsibility | Original files below |
| --- | --- | ---: |
| [context/](context/AGENTS.md) | Test package for execution-context propagation into feature-based delegation in dragon-rider-rune-ward. | 5 |
| [exception/](exception/AGENTS.md) | Test package for exception fixtures used by AOP tests in dragon-rider-rune-ward. | 1 |
| [goodbye/](goodbye/AGENTS.md) | Test package for alternate service implementations used by feature advice in dragon-rider-rune-ward. | 4 |
| [greeting/](greeting/AGENTS.md) | Test package for feature-selected greeting implementations and their tests in dragon-rider-rune-ward. | 5 |
| [limit/](limit/AGENTS.md) | Test package for invalid-parameter fixtures for AOP edge cases in dragon-rider-rune-ward. | 1 |
| [noalterbean/](noalterbean/AGENTS.md) | Test package for feature advice where no alternate bean is configured in dragon-rider-rune-ward. | 3 |
| [noannotation/](noannotation/AGENTS.md) | Test package for explicit proxy/advisor behavior without feature annotations in dragon-rider-rune-ward. | 5 |
| [service/](service/AGENTS.md) | Test package for service/repository stereotypes and feature-based delegation in dragon-rider-rune-ward. | 9 |
| [wholeclass/](wholeclass/AGENTS.md) | Test package for class-level feature interception and implementation switching in dragon-rider-rune-ward. | 5 |

There are no direct source/resource files here; implementation files are in the child directories listed above.

## Change guidance

- Reuse the module test setup and shared contract superclasses; inspect inherited tests as well as local @Test methods.
- Keep referenced XML, SQL, properties, or backend fixtures aligned with test initialization. Integration naming and lifecycle are described in the module/project guides.
