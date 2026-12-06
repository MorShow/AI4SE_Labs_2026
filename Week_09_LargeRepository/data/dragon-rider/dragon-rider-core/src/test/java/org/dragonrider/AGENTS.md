<!-- Hierarchical repository guide. Keep paths and responsibilities aligned with the source. -->
# Agent guide: dragon-rider/dragon-rider-core/src/test/java/org/dragonrider

Test package and support fixtures for feature-toggle API, domain contracts, typed properties, in-memory and JDBC stores, XML configuration, strategies, caching, authorization, and audit infrastructure.

Parent context: [../AGENTS.md](../AGENTS.md). Owning module: [dragon-rider-core](../../../../../AGENTS.md). Project overview: [architecture/build guide](../../../../../../AGENTS.md).

## Immediate subdirectories

| Child guide | Responsibility | Original files below |
| --- | --- | ---: |
| [lab/](lab/AGENTS.md) | Test package for experimental property-driven feature/context/strategy fixtures outside the public production API in dragon-rider-core. | 5 |
| [test/](test/AGENTS.md) | Test package and support fixtures for feature-toggle API, domain contracts, typed properties, in-memory and JDBC stores, XML configuration, strategies, caching, authorization, and audit infrastructure. | 60 |

There are no direct source/resource files here; implementation files are in the child directories listed above.

## Change guidance

- Reuse the module test setup and shared contract superclasses; inspect inherited tests as well as local @Test methods.
- Keep referenced XML, SQL, properties, or backend fixtures aligned with test initialization. Integration naming and lifecycle are described in the module/project guides.
