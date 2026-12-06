<!-- Hierarchical repository guide. Keep paths and responsibilities aligned with the source. -->
# Agent guide: dragon-rider/dragon-rider-strategy-oracle-brew/src/test/java/org/dragonrider/oraclebrew

Test package and support fixtures for drools/KIE rule-engine strategy using request facts, rule files or a named knowledge base, and XML-configured examples.

Parent context: [../AGENTS.md](../AGENTS.md). Owning module: [dragon-rider-strategy-oracle-brew](../../../../../../AGENTS.md). Project overview: [architecture/build guide](../../../../../../../AGENTS.md).

This is a leaf directory; there are no child directories in the inspected snapshot.

## Direct files

| File | Responsibility and useful details |
| --- | --- |
| [DragonRiderOracleBrewDRLFilesXml.java](DragonRiderOracleBrewDRLFilesXml.java) | JUnit test class with 1 local @Test method. Declaration: `public class DragonRiderOracleBrewDRLFilesXml`. Methods: `testOracleBrewStrategyDRLFiles`. |
| [DragonRiderOracleBrewKBaseProgrammatic.java](DragonRiderOracleBrewKBaseProgrammatic.java) | JUnit test class with 1 local @Test method. Declaration: `public class DragonRiderOracleBrewKBaseProgrammatic`. Methods: `testOracleBrewStrategyFromkBaseName`. |
| [DragonRiderOracleBrewKBaseXml.java](DragonRiderOracleBrewKBaseXml.java) | JUnit test class with 1 local @Test method. Declaration: `public class DragonRiderOracleBrewKBaseXml`. Methods: `testOracleBrewStrategyFromkBaseName`. |

## Change guidance

- Reuse the module test setup and shared contract superclasses; inspect inherited tests as well as local @Test methods.
- Keep referenced XML, SQL, properties, or backend fixtures aligned with test initialization. Integration naming and lifecycle are described in the module/project guides.

## Related project types imported here

| Type | Local consumers |
| --- | --- |
| [DragonRider](../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/DragonRider.java) | `DragonRiderOracleBrewDRLFilesXml`, `DragonRiderOracleBrewKBaseProgrammatic`, `DragonRiderOracleBrewKBaseXml` |
| [Feature](../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/core/Feature.java) | `DragonRiderOracleBrewKBaseProgrammatic` |
