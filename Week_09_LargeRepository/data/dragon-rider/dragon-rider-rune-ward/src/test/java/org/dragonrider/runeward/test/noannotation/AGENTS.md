<!-- Hierarchical repository guide. Keep paths and responsibilities aligned with the source. -->
# Agent guide: dragon-rider/dragon-rider-rune-ward/src/test/java/org/dragonrider/runeward/test/noannotation

Test package for explicit proxy/advisor behavior without feature annotations in dragon-rider-rune-ward.

Parent context: [../AGENTS.md](../AGENTS.md). Owning module: [dragon-rider-rune-ward](../../../../../../../../AGENTS.md). Project overview: [architecture/build guide](../../../../../../../../../AGENTS.md).

This is a leaf directory; there are no child directories in the inspected snapshot.

## Direct files

| File | Responsibility and useful details |
| --- | --- |
| [GreetingService2.java](GreetingService2.java) | Test fixture, example, or helper used by this module tests. Declaration: `public interface GreetingService2`. |
| [GreetingServiceEnglishImpl2.java](GreetingServiceEnglishImpl2.java) | Test fixture, example, or helper used by this module tests. Declaration: `public class GreetingServiceEnglishImpl2 implements GreetingService2`. Methods: `sayHello`, `sayHelloWithClass`, `sayGerman`, `sayHallow`. |
| [GreetingServiceFrenchImpl2.java](GreetingServiceFrenchImpl2.java) | Test fixture, example, or helper used by this module tests. Declaration: `public class GreetingServiceFrenchImpl2 implements GreetingService2`. Methods: `sayHello`, `sayHelloWithClass`, `sayHallow`. |
| [GreetingServiceGermanImpl.java](GreetingServiceGermanImpl.java) | Test fixture, example, or helper used by this module tests. Declaration: `public class GreetingServiceGermanImpl implements GreetingService2`. Methods: `sayHello`, `sayHelloWithClass`, `sayHallow`. |
| [RuneWardWithoutAnnotationTest.java](RuneWardWithoutAnnotationTest.java) | JUnit test class with 3 local @Test methods. Declaration: `public class RuneWardWithoutAnnotationTest`. Methods: `testRUNEWARD`, `testRUNEWARDAlterClassSpring`, `testRUNEWARDAlterClass`. |

## Change guidance

- Reuse the module test setup and shared contract superclasses; inspect inherited tests as well as local @Test methods.
- Keep referenced XML, SQL, properties, or backend fixtures aligned with test initialization. Integration naming and lifecycle are described in the module/project guides.

## Related project types imported here

| Type | Local consumers |
| --- | --- |
| [DragonRider](../../../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/DragonRider.java) | `RuneWardWithoutAnnotationTest` |
| [Flip](../../../../../../../main/java/org/dragonrider/runeward/Flip.java) | `GreetingService2`, `GreetingServiceEnglishImpl2` |
