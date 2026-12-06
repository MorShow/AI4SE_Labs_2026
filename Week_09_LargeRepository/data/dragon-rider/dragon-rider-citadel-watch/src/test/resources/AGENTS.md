<!-- Hierarchical repository guide. Keep paths and responsibilities aligned with the source. -->
# Agent guide: dragon-rider/dragon-rider-citadel-watch/src/test/resources

Test classpath fixtures for dragon-rider-citadel-watch: configuration, datasets, and any local backend/schema setup used by its Java tests.

Parent context: [../AGENTS.md](../AGENTS.md). Owning module: [dragon-rider-citadel-watch](../../../AGENTS.md). Project overview: [architecture/build guide](../../../../AGENTS.md).

This is a leaf directory; there are no child directories in the inspected snapshot.

## Direct files

| File | Responsibility and useful details |
| --- | --- |
| [applicationContext-dragon-rider-citadel-watch-test.xml](applicationContext-dragon-rider-citadel-watch-test.xml) | Spring bean-wiring fixture: `exporter`, `citadel-watchAttributeSource`, `assembler`, `namingStrategy`, `dragon-rider`. |
| [test-dragon-rider-citadel-watch.xml](test-dragon-rider-citadel-watch.xml) | Feature/property XML configuration fixture; 3 feature elements and 0 property elements. |

## Change guidance

- Reuse the module test setup and shared contract superclasses; inspect inherited tests as well as local @Test methods.
- Keep referenced XML, SQL, properties, or backend fixtures aligned with test initialization. Integration naming and lifecycle are described in the module/project guides.
