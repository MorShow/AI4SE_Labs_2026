<!-- Hierarchical repository guide. Keep paths and responsibilities aligned with the source. -->
# Agent guide: dragon-rider/dragon-rider-webapi-gryphon-codex/src/test/resources

Test classpath fixtures for dragon-rider-webapi-gryphon-codex: configuration, datasets, and any local backend/schema setup used by its Java tests.

Parent context: [../AGENTS.md](../AGENTS.md). Owning module: [dragon-rider-webapi-gryphon-codex](../../../AGENTS.md). Project overview: [architecture/build guide](../../../../AGENTS.md).

This is a leaf directory; there are no child directories in the inspected snapshot.

## Direct files

| File | Responsibility and useful details |
| --- | --- |
| [dragon-rider.xml](dragon-rider.xml) | Feature/property XML configuration fixture; 9 feature elements and 0 property elements. |
| [spring-context.xml](spring-context.xml) | Spring bean-wiring fixture: `dragon-rider`, `dragon-rider.store`. |
| [test-WebApi-context.xml](test-WebApi-context.xml) | Spring bean-wiring fixture: `dragon-rider`, `dragon-rider.store`, `dragon-rider.webapi.store`. |

## Change guidance

- Reuse the module test setup and shared contract superclasses; inspect inherited tests as well as local @Test methods.
- Keep referenced XML, SQL, properties, or backend fixtures aligned with test initialization. Integration naming and lifecycle are described in the module/project guides.
