<!-- Hierarchical repository guide. Keep paths and responsibilities aligned with the source. -->
# Agent guide: dragon-rider/dragon-rider-rune-ward/src/test/java/org/dragonrider/runeward/test/limit

Test package for invalid-parameter fixtures for AOP edge cases in dragon-rider-rune-ward.

Parent context: [../AGENTS.md](../AGENTS.md). Owning module: [dragon-rider-rune-ward](../../../../../../../../AGENTS.md). Project overview: [architecture/build guide](../../../../../../../../../AGENTS.md).

This is a leaf directory; there are no child directories in the inspected snapshot.

## Direct files

| File | Responsibility and useful details |
| --- | --- |
| [InvalidParameter.java](InvalidParameter.java) | JUnit test class with 1 local @Test method. Declaration: `public class InvalidParameter`. Methods: `testInvalidParameter`, `proceed`. 6 distinct public/protected method names in total. Empty or null-only bodies include `doIt`, `proceed`, `getStaticPart`, `getArguments`; inspect whether they are intentional no-ops or unfinished operations. |

## Change guidance

- Reuse the module test setup and shared contract superclasses; inspect inherited tests as well as local @Test methods.
- Keep referenced XML, SQL, properties, or backend fixtures aligned with test initialization. Integration naming and lifecycle are described in the module/project guides.

## Related project types imported here

| Type | Local consumers |
| --- | --- |
| [DragonRider](../../../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/DragonRider.java) | `InvalidParameter` |
| [FeatureAdvisor](../../../../../../../main/java/org/dragonrider/runeward/FeatureAdvisor.java) | `InvalidParameter` |
| [Flip](../../../../../../../main/java/org/dragonrider/runeward/Flip.java) | `InvalidParameter` |
