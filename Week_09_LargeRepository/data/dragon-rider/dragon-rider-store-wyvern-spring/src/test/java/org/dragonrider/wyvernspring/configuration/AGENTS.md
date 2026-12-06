<!-- Hierarchical repository guide. Keep paths and responsibilities aligned with the source. -->
# Agent guide: dragon-rider/dragon-rider-store-wyvern-spring/src/test/java/org/dragonrider/wyvernspring/configuration

Test package for backend connection/configuration wiring in dragon-rider-store-wyvern-spring.

Parent context: [../AGENTS.md](../AGENTS.md). Owning module: [dragon-rider-store-wyvern-spring](../../../../../../../AGENTS.md). Project overview: [architecture/build guide](../../../../../../../../AGENTS.md).

This is a leaf directory; there are no child directories in the inspected snapshot.

## Direct files

| File | Responsibility and useful details |
| --- | --- |
| [ESConfigurationTest.java](ESConfigurationTest.java) | Test subclass or test support; inherited coverage may come from its superclass. Declaration: `public class ESConfigurationTest`. Methods: `elasticsearchTemplate`, `client`. |

## Change guidance

- Reuse the module test setup and shared contract superclasses; inspect inherited tests as well as local @Test methods.
- Keep referenced XML, SQL, properties, or backend fixtures aligned with test initialization. Integration naming and lifecycle are described in the module/project guides.
