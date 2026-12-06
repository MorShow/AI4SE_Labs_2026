<!-- Hierarchical repository guide. Keep paths and responsibilities aligned with the source. -->
# Agent guide: dragon-rider/dragon-rider-herald-hall/src/test/resources

Test classpath fixtures for dragon-rider-herald-hall: configuration, datasets, and any local backend/schema setup used by its Java tests.

Parent context: [../AGENTS.md](../AGENTS.md). Owning module: [dragon-rider-herald-hall](../../../AGENTS.md). Project overview: [architecture/build guide](../../../../AGENTS.md).

This is a leaf directory; there are no child directories in the inspected snapshot.

## Direct files

| File | Responsibility and useful details |
| --- | --- |
| [dragon-rider-herald-hall-config.xml](dragon-rider-herald-hall-config.xml) | Spring bean-wiring fixture: `dev`, `int`, `INT.STORE`. |
| [dragon-rider-herald-hall-features.xml](dragon-rider-herald-hall-features.xml) | Feature/property XML configuration fixture; 5 feature elements and 15 property elements. |
| [main.cmd](main.cmd) | Windows command-line launch example in the shell test fixtures. |

## Change guidance

- Reuse the module test setup and shared contract superclasses; inspect inherited tests as well as local @Test methods.
- Keep referenced XML, SQL, properties, or backend fixtures aligned with test initialization. Integration naming and lifecycle are described in the module/project guides.
