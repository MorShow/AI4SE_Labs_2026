<!-- Hierarchical repository guide. Keep paths and responsibilities aligned with the source. -->
# Agent guide: dragon-rider/dragon-rider-test/src/test/java/org/dragonrider/test

Test package and support fixtures for reusable JUnit 4 contract suites, assertion helpers, security doubles, and a common XML dataset for adapter tests.

Parent context: [../AGENTS.md](../AGENTS.md). Owning module: [dragon-rider-test](../../../../../../AGENTS.md). Project overview: [architecture/build guide](../../../../../../../AGENTS.md).

## Immediate subdirectories

| Child guide | Responsibility | Original files below |
| --- | --- | ---: |
| [security/](security/AGENTS.md) | Test package for authorization and permission handling in dragon-rider-test. | 2 |
| [store/](store/AGENTS.md) | Test package for feature/property store operations, shared adapter contracts, schema setup, and error handling in dragon-rider-test. | 7 |

There are no direct source/resource files here; implementation files are in the child directories listed above.

## Change guidance

- Reuse the module test setup and shared contract superclasses; inspect inherited tests as well as local @Test methods.
- Keep referenced XML, SQL, properties, or backend fixtures aligned with test initialization. Integration naming and lifecycle are described in the module/project guides.
