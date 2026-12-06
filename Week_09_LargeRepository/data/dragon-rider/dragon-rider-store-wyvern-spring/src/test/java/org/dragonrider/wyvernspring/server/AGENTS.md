<!-- Hierarchical repository guide. Keep paths and responsibilities aligned with the source. -->
# Agent guide: dragon-rider/dragon-rider-store-wyvern-spring/src/test/java/org/dragonrider/wyvernspring/server

Test package for embedded backend-server support for adapter tests in dragon-rider-store-wyvern-spring.

Parent context: [../AGENTS.md](../AGENTS.md). Owning module: [dragon-rider-store-wyvern-spring](../../../../../../../AGENTS.md). Project overview: [architecture/build guide](../../../../../../../../AGENTS.md).

This is a leaf directory; there are no child directories in the inspected snapshot.

## Direct files

| File | Responsibility and useful details |
| --- | --- |
| [EmbeddedWyvernSpringServer.java](EmbeddedWyvernSpringServer.java) | Test fixture, example, or helper used by this module tests. Declaration: `public class EmbeddedWyvernSpringServer`. Methods: `builder`, `clusterName`, `dataDirectory`, `health`, `start`. Empty or null-only bodies include `Builder`; inspect whether they are intentional no-ops or unfinished operations. |

## Change guidance

- Reuse the module test setup and shared contract superclasses; inspect inherited tests as well as local @Test methods.
- Keep referenced XML, SQL, properties, or backend fixtures aligned with test initialization. Integration naming and lifecycle are described in the module/project guides.
