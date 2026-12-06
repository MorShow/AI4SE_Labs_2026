<!-- Hierarchical repository guide. Keep paths and responsibilities aligned with the source. -->
# Agent guide: dragon-rider/dragon-rider-rune-ward/src/test/resources

Test classpath fixtures for dragon-rider-rune-ward: configuration, datasets, and any local backend/schema setup used by its Java tests.

Parent context: [../AGENTS.md](../AGENTS.md). Owning module: [dragon-rider-rune-ward](../../../AGENTS.md). Project overview: [architecture/build guide](../../../../AGENTS.md).

This is a leaf directory; there are no child directories in the inspected snapshot.

## Direct files

| File | Responsibility and useful details |
| --- | --- |
| [applicationContext-dragon-rider-placeholder.xml](applicationContext-dragon-rider-placeholder.xml) | Spring bean-wiring fixture: `pp`. |
| [applicationContext-dragon-rider-rune-ward-test.xml](applicationContext-dragon-rider-rune-ward-test.xml) | Spring bean-wiring fixture: `dragon-rider`. |
| [applicationContext-no-annotation.xml](applicationContext-no-annotation.xml) | Spring bean-wiring fixture: `dragon-rider`, `greeting.noannotation.english`, `greeting.noannotation.french`, `ff.advisor`, `ff.autoproxy`. |
| [dragon-rider-test.xml](dragon-rider-test.xml) | Feature/property XML configuration fixture; 1 feature elements and 8 property elements. |
| [springctx-dragonridertags-1.xml](springctx-dragonridertags-1.xml) | Spring bean-wiring fixture. |
| [springctx-dragonridertags-2.xml](springctx-dragonridertags-2.xml) | Spring bean-wiring fixture. |
| [springctx-dragonridertags-3.xml](springctx-dragonridertags-3.xml) | Spring bean-wiring fixture: `refManager`. |

## Change guidance

- Reuse the module test setup and shared contract superclasses; inspect inherited tests as well as local @Test methods.
- Keep referenced XML, SQL, properties, or backend fixtures aligned with test initialization. Integration naming and lifecycle are described in the module/project guides.
