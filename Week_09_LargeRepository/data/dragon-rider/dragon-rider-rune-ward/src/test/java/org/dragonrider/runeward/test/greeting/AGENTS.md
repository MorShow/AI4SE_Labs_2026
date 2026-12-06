<!-- Hierarchical repository guide. Keep paths and responsibilities aligned with the source. -->
# Agent guide: dragon-rider/dragon-rider-rune-ward/src/test/java/org/dragonrider/runeward/test/greeting

Test package for feature-selected greeting implementations and their tests in dragon-rider-rune-ward.

Parent context: [../AGENTS.md](../AGENTS.md). Owning module: [dragon-rider-rune-ward](../../../../../../../../AGENTS.md). Project overview: [architecture/build guide](../../../../../../../../../AGENTS.md).

This is a leaf directory; there are no child directories in the inspected snapshot.

## Direct files

| File | Responsibility and useful details |
| --- | --- |
| [GreetingService.java](GreetingService.java) | Test fixture, example, or helper used by this module tests. Declaration: `public interface GreetingService`. |
| [GreetingServiceEnglishImpl.java](GreetingServiceEnglishImpl.java) | Test fixture, example, or helper used by this module tests. Declaration: `public class GreetingServiceEnglishImpl implements GreetingService`. Methods: `sayHello`, `sayHelloWithClass`. |
| [GreetingServiceFrenchImpl.java](GreetingServiceFrenchImpl.java) | Test fixture, example, or helper used by this module tests. Declaration: `public class GreetingServiceFrenchImpl implements GreetingService`. Methods: `sayHello`, `sayHelloWithClass`. |
| [GreetingServiceTest.java](GreetingServiceTest.java) | JUnit test class with 3 local @Test methods. Declaration: `public class GreetingServiceTest`. Methods: `testRUNEWARD`, `testRUNEWARDWithParameter`, `testRUNEWARDWithThreadLocal`, `disable`. |
| [package-info.java](package-info.java) | Package declaration/documentation; no executable class is declared. Source includes TODO/FIXME notes. |

## Change guidance

- Reuse the module test setup and shared contract superclasses; inspect inherited tests as well as local @Test methods.
- Keep referenced XML, SQL, properties, or backend fixtures aligned with test initialization. Integration naming and lifecycle are described in the module/project guides.

## Related project types imported here

| Type | Local consumers |
| --- | --- |
| [DragonRider](../../../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/DragonRider.java) | `GreetingServiceTest` |
| [ToggleContext](../../../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/core/ToggleContext.java) | `GreetingServiceTest` |
| [Flip](../../../../../../../main/java/org/dragonrider/runeward/Flip.java) | `GreetingService` |
| [ContextService](../context/ContextService.java) | `GreetingServiceTest` |
