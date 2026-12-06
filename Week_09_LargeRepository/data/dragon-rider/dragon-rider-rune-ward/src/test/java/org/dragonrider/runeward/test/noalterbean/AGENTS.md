<!-- Hierarchical repository guide. Keep paths and responsibilities aligned with the source. -->
# Agent guide: dragon-rider/dragon-rider-rune-ward/src/test/java/org/dragonrider/runeward/test/noalterbean

Test package for feature advice where no alternate bean is configured in dragon-rider-rune-ward.

Parent context: [../AGENTS.md](../AGENTS.md). Owning module: [dragon-rider-rune-ward](../../../../../../../../AGENTS.md). Project overview: [architecture/build guide](../../../../../../../../../AGENTS.md).

This is a leaf directory; there are no child directories in the inspected snapshot.

## Direct files

| File | Responsibility and useful details |
| --- | --- |
| [SampleService.java](SampleService.java) | Test fixture, example, or helper used by this module tests. Declaration: `public interface SampleService`. |
| [SampleServiceFeature.java](SampleServiceFeature.java) | Test fixture, example, or helper used by this module tests. Declaration: `public class SampleServiceFeature implements SampleService`. Methods: `someAwesomeFeature`. |
| [SampleServiceFeatureTest.java](SampleServiceFeatureTest.java) | JUnit test class with 1 local @Test method. Declaration: `public class SampleServiceFeatureTest`. Methods: `testRUNEWARD`. |

## Change guidance

- Reuse the module test setup and shared contract superclasses; inspect inherited tests as well as local @Test methods.
- Keep referenced XML, SQL, properties, or backend fixtures aligned with test initialization. Integration naming and lifecycle are described in the module/project guides.

## Related project types imported here

| Type | Local consumers |
| --- | --- |
| [DragonRider](../../../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/DragonRider.java) | `SampleServiceFeatureTest` |
| [Flip](../../../../../../../main/java/org/dragonrider/runeward/Flip.java) | `SampleService` |
| [AssertDragonRider](../../../../../../../../../dragon-rider-test/src/main/java/org/dragonrider/test/AssertDragonRider.java) | `SampleServiceFeatureTest` |
