<!-- Hierarchical repository guide. Keep paths and responsibilities aligned with the source. -->
# Agent guide: dragon-rider/dragon-rider-store-sorceress-chronicle/src/test/java/org/dragonrider/sorceresschronicle

Test package and support fixtures for partial Cassandra integration containing CQL schema/query resources, constants, a row mapper, and an exploratory test.

Parent context: [../AGENTS.md](../AGENTS.md). Owning module: [dragon-rider-store-sorceress-chronicle](../../../../../../AGENTS.md). Project overview: [architecture/build guide](../../../../../../../AGENTS.md).

This is a leaf directory; there are no child directories in the inspected snapshot.

## Direct files

| File | Responsibility and useful details |
| --- | --- |
| [SorceressChronicleTest.java](SorceressChronicleTest.java) | JUnit test class with 8 local @Test methods. Declaration: `public class SorceressChronicleTest`. Methods: `startEmbeddedSorceressChronicle`, `testSorceressChronicleConstant`, `testSorceressChronicleMapper`, `testSorceressChronicleQueryBuilder`, `testSorceressChronicleConnection`, `testSorceressChronicleConnectionEmpty`, `testSorceressChronicleConnectionAuth`, `testSorceressChronicleNoHost`, `testSorceressChronicleNoHost3`. |

## Change guidance

- Reuse the module test setup and shared contract superclasses; inspect inherited tests as well as local @Test methods.
- Keep referenced XML, SQL, properties, or backend fixtures aligned with test initialization. Integration naming and lifecycle are described in the module/project guides.

## Related project types imported here

| Type | Local consumers |
| --- | --- |
| [EventConstants](../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/audit/EventConstants.java) | `SorceressChronicleTest` |
| [EventQueryDefinition](../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/audit/EventQueryDefinition.java) | `SorceressChronicleTest` |
