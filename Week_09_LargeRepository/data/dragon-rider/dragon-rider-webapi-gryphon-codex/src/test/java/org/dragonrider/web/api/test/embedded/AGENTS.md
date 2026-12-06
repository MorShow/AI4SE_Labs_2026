<!-- Hierarchical repository guide. Keep paths and responsibilities aligned with the source. -->
# Agent guide: dragon-rider/dragon-rider-webapi-gryphon-codex/src/test/java/org/dragonrider/web/api/test/embedded

Test package for embedded HTTP application setup and requests in dragon-rider-webapi-gryphon-codex.

Parent context: [../AGENTS.md](../AGENTS.md). Owning module: [dragon-rider-webapi-gryphon-codex](../../../../../../../../../AGENTS.md). Project overview: [architecture/build guide](../../../../../../../../../../AGENTS.md).

This is a leaf directory; there are no child directories in the inspected snapshot.

## Direct files

| File | Responsibility and useful details |
| --- | --- |
| [DRAGONRIDERIntegrationTest.java](DRAGONRIDERIntegrationTest.java) | JUnit test class with 1 local @Test method. Declaration: `public class DRAGONRIDERIntegrationTest extends AbstractEmbeddedGrizzlyIntegrationTest`. Methods: `testDragonRider`. |

## Change guidance

- Reuse the module test setup and shared contract superclasses; inspect inherited tests as well as local @Test methods.
- Keep referenced XML, SQL, properties, or backend fixtures aligned with test initialization. Integration naming and lifecycle are described in the module/project guides.
