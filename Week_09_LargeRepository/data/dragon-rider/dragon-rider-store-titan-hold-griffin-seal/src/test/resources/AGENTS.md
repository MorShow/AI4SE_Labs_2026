<!-- Hierarchical repository guide. Keep paths and responsibilities aligned with the source. -->
# Agent guide: dragon-rider/dragon-rider-store-titan-hold-griffin-seal/src/test/resources

Test classpath fixtures for dragon-rider-store-titan-hold-griffin-seal: configuration, datasets, and any local backend/schema setup used by its Java tests.

Parent context: [../AGENTS.md](../AGENTS.md). Owning module: [dragon-rider-store-titan-hold-griffin-seal](../../../AGENTS.md). Project overview: [architecture/build guide](../../../../AGENTS.md).

This is a leaf directory; there are no child directories in the inspected snapshot.

## Direct files

| File | Responsibility and useful details |
| --- | --- |
| [dragon-rider-properties.xml](dragon-rider-properties.xml) | Feature/property XML configuration fixture; 0 feature elements and 5 property elements. |

## Change guidance

- Reuse the module test setup and shared contract superclasses; inspect inherited tests as well as local @Test methods.
- Keep referenced XML, SQL, properties, or backend fixtures aligned with test initialization. Integration naming and lifecycle are described in the module/project guides.
