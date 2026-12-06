<!-- Hierarchical repository guide. Keep paths and responsibilities aligned with the source. -->
# Agent guide: dragon-rider/dragon-rider-store-phoenix-nest/src/test/resources

Test classpath fixtures for dragon-rider-store-phoenix-nest: configuration, datasets, and any local backend/schema setup used by its Java tests.

Parent context: [../AGENTS.md](../AGENTS.md). Owning module: [dragon-rider-store-phoenix-nest](../../../AGENTS.md). Project overview: [architecture/build guide](../../../../AGENTS.md).

This is a leaf directory; there are no child directories in the inspected snapshot.

## Direct files

| File | Responsibility and useful details |
| --- | --- |
| [dragon-rider.xml](dragon-rider.xml) | XML test/configuration fixture with root element `features`. |
| [logback.xml](logback.xml) | Logging configuration for test execution. |
| [test-phoenix-nest-applicationContext.xml](test-phoenix-nest-applicationContext.xml) | XML fixture that does not parse as a standalone XML document; malformed inputs may intentionally test parser errors. |

## Change guidance

- Reuse the module test setup and shared contract superclasses; inspect inherited tests as well as local @Test methods.
- Keep referenced XML, SQL, properties, or backend fixtures aligned with test initialization. Integration naming and lifecycle are described in the module/project guides.
