<!-- Hierarchical repository guide. Keep paths and responsibilities aligned with the source. -->
# Agent guide: dragon-rider/dragon-rider-webapi-gryphon-codex/src/test/java/org/dragonrider/web/api

Test package and support fixtures for jersey 2 application wiring, request filters, HTTP client utilities, REST-backed stores, and HTTP integration tests.

Parent context: [../AGENTS.md](../AGENTS.md). Owning module: [dragon-rider-webapi-gryphon-codex](../../../../../../../AGENTS.md). Project overview: [architecture/build guide](../../../../../../../../AGENTS.md).

## Immediate subdirectories

| Child guide | Responsibility | Original files below |
| --- | --- | ---: |
| [test/](test/AGENTS.md) | Test package and support fixtures for jersey 2 application wiring, request filters, HTTP client utilities, REST-backed stores, and HTTP integration tests. | 20 |

There are no direct source/resource files here; implementation files are in the child directories listed above.

## Change guidance

- Reuse the module test setup and shared contract superclasses; inspect inherited tests as well as local @Test methods.
- Keep referenced XML, SQL, properties, or backend fixtures aligned with test initialization. Integration naming and lifecycle are described in the module/project guides.
