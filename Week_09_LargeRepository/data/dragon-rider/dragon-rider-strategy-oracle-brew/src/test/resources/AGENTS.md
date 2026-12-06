<!-- Hierarchical repository guide. Keep paths and responsibilities aligned with the source. -->
# Agent guide: dragon-rider/dragon-rider-strategy-oracle-brew/src/test/resources

Test classpath fixtures for dragon-rider-strategy-oracle-brew: configuration, datasets, and any local backend/schema setup used by its Java tests.

Parent context: [../AGENTS.md](../AGENTS.md). Owning module: [dragon-rider-strategy-oracle-brew](../../../AGENTS.md). Project overview: [architecture/build guide](../../../../AGENTS.md).

## Immediate subdirectories

| Child guide | Responsibility | Original files below |
| --- | --- | ---: |
| [META-INF/](META-INF/AGENTS.md) | KIE module metadata defining the knowledge base/session used by rule-engine tests. | 1 |

## Direct files

| File | Responsibility and useful details |
| --- | --- |
| [dragon-rider-drl.xml](dragon-rider-drl.xml) | Feature/property XML configuration fixture; 1 feature elements and 0 property elements. |
| [dragon-rider-kbase.xml](dragon-rider-kbase.xml) | Feature/property XML configuration fixture; 1 feature elements and 0 property elements. |
| [dragon-riderOracleBrewSample.drl](dragon-riderOracleBrewSample.drl) | Sample Drools rules used by the rule-engine strategy tests. |

## Change guidance

- Reuse the module test setup and shared contract superclasses; inspect inherited tests as well as local @Test methods.
- Keep referenced XML, SQL, properties, or backend fixtures aligned with test initialization. Integration naming and lifecycle are described in the module/project guides.
