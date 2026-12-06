<!-- Hierarchical repository guide. Keep paths and responsibilities aligned with the source. -->
# Agent guide: dragon-rider/dragon-rider-rune-ward/src/test/java/org/dragonrider/runeward/test/goodbye

Test package for alternate service implementations used by feature advice in dragon-rider-rune-ward.

Parent context: [../AGENTS.md](../AGENTS.md). Owning module: [dragon-rider-rune-ward](../../../../../../../../AGENTS.md). Project overview: [architecture/build guide](../../../../../../../../../AGENTS.md).

This is a leaf directory; there are no child directories in the inspected snapshot.

## Direct files

| File | Responsibility and useful details |
| --- | --- |
| [GoodbyeService.java](GoodbyeService.java) | Test fixture, example, or helper used by this module tests. Declaration: `public interface GoodbyeService`. |
| [GoodbyeServiceEnglishImpl.java](GoodbyeServiceEnglishImpl.java) | Test fixture, example, or helper used by this module tests. Declaration: `public class GoodbyeServiceEnglishImpl implements GoodbyeService`. Methods: `sayGoodbye`, `sayGoodbyeWithClass`, `sayGoodbyeThrowException`, `sayGoodbyeWithClassThrowException`, `sayGoodbyeInvocationTargetExceptionNull`, `sayGoodbyeWithClassInvocationTargetExceptionNull`. |
| [GoodbyeServiceFrenchImpl.java](GoodbyeServiceFrenchImpl.java) | Test fixture, example, or helper used by this module tests. Declaration: `public class GoodbyeServiceFrenchImpl implements GoodbyeService`. Methods: `sayGoodbye`, `sayGoodbyeWithClass`, `sayGoodbyeThrowException`, `sayGoodbyeWithClassThrowException`, `sayGoodbyeInvocationTargetExceptionNull`, `sayGoodbyeWithClassInvocationTargetExceptionNull`. |
| [package-info.java](package-info.java) | Package declaration/documentation; no executable class is declared. Source includes TODO/FIXME notes. |

## Change guidance

- Reuse the module test setup and shared contract superclasses; inspect inherited tests as well as local @Test methods.
- Keep referenced XML, SQL, properties, or backend fixtures aligned with test initialization. Integration naming and lifecycle are described in the module/project guides.

## Related project types imported here

| Type | Local consumers |
| --- | --- |
| [Flip](../../../../../../../main/java/org/dragonrider/runeward/Flip.java) | `GoodbyeService` |
| [ApplicationException](../exception/ApplicationException.java) | `GoodbyeServiceEnglishImpl`, `GoodbyeServiceFrenchImpl` |
