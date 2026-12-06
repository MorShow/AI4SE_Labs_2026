<!-- Hierarchical repository guide. Keep paths and responsibilities aligned with the source. -->
# Agent guide: dragon-rider/dragon-rider-strategy-oracle-brew/src/test/resources/META-INF

KIE module metadata defining the knowledge base/session used by rule-engine tests.

Parent context: [../AGENTS.md](../AGENTS.md). Owning module: [dragon-rider-strategy-oracle-brew](../../../../AGENTS.md). Project overview: [architecture/build guide](../../../../../AGENTS.md).

This is a leaf directory; there are no child directories in the inspected snapshot.

## Direct files

| File | Responsibility and useful details |
| --- | --- |
| [kmodule.xml](kmodule.xml) | Drools/KIE knowledge-base and session declaration for rule-engine tests. |

## Change guidance

- Reuse the module test setup and shared contract superclasses; inspect inherited tests as well as local @Test methods.
- Keep referenced XML, SQL, properties, or backend fixtures aligned with test initialization. Integration naming and lifecycle are described in the module/project guides.
