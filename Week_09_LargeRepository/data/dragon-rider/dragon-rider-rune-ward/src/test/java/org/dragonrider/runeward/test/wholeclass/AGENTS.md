<!-- Hierarchical repository guide. Keep paths and responsibilities aligned with the source. -->
# Agent guide: dragon-rider/dragon-rider-rune-ward/src/test/java/org/dragonrider/runeward/test/wholeclass

Test package for class-level feature interception and implementation switching in dragon-rider-rune-ward.

Parent context: [../AGENTS.md](../AGENTS.md). Owning module: [dragon-rider-rune-ward](../../../../../../../../AGENTS.md). Project overview: [architecture/build guide](../../../../../../../../../AGENTS.md).

This is a leaf directory; there are no child directories in the inspected snapshot.

## Direct files

| File | Responsibility and useful details |
| --- | --- |
| [package-info.java](package-info.java) | Package declaration/documentation; no executable class is declared. Source includes TODO/FIXME notes. |
| [WholeClassFlipping.java](WholeClassFlipping.java) | Test fixture, example, or helper used by this module tests. Declaration: `public interface WholeClassFlipping`. Methods: `hello1`, `hello2`. |
| [WholeClassFlippingEnglish.java](WholeClassFlippingEnglish.java) | Test fixture, example, or helper used by this module tests. Declaration: `public class WholeClassFlippingEnglish implements WholeClassFlipping`. Methods: `hello1`, `hello2`. |
| [WholeClassFlippingFrench.java](WholeClassFlippingFrench.java) | Test fixture, example, or helper used by this module tests. Declaration: `public class WholeClassFlippingFrench implements WholeClassFlipping`. Methods: `hello1`, `hello2`. |
| [WholeClassFlippingTest.java](WholeClassFlippingTest.java) | JUnit test class with 1 local @Test method. Declaration: `public class WholeClassFlippingTest`. Methods: `testRUNEWARDClass`, `disable`. |

## Change guidance

- Reuse the module test setup and shared contract superclasses; inspect inherited tests as well as local @Test methods.
- Keep referenced XML, SQL, properties, or backend fixtures aligned with test initialization. Integration naming and lifecycle are described in the module/project guides.

## Related project types imported here

| Type | Local consumers |
| --- | --- |
| [DragonRider](../../../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/DragonRider.java) | `WholeClassFlippingTest` |
| [Flip](../../../../../../../main/java/org/dragonrider/runeward/Flip.java) | `WholeClassFlipping` |
