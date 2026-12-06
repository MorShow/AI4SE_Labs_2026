<!-- Hierarchical repository guide. Keep paths and responsibilities aligned with the source. -->
# Agent guide: dragon-rider/dragon-rider-rune-ward/src/test/java/org/dragonrider/runeward

Test package and support fixtures for spring AOP integration for feature-based method delegation, annotation injection, XML namespace parsing, and property placeholders.

Parent context: [../AGENTS.md](../AGENTS.md). Owning module: [dragon-rider-rune-ward](../../../../../../AGENTS.md). Project overview: [architecture/build guide](../../../../../../../AGENTS.md).

## Immediate subdirectories

| Child guide | Responsibility | Original files below |
| --- | --- | ---: |
| [cglib/](cglib/AGENTS.md) | Test package for CGLIB-backed Spring proxy behavior in dragon-rider-rune-ward. | 3 |
| [tag/](tag/AGENTS.md) | Test package for Spring feature/property annotation injection in dragon-rider-rune-ward. | 2 |
| [test/](test/AGENTS.md) | Test package and support fixtures for spring AOP integration for feature-based method delegation, annotation injection, XML namespace parsing, and property placeholders. | 38 |

## Direct files

| File | Responsibility and useful details |
| --- | --- |
| [FeatureAdvisorBisTest.java](FeatureAdvisorBisTest.java) | JUnit test class with 1 local @Test method. Declaration: `public class FeatureAdvisorBisTest`. Methods: `foo`, `testInvalid`. |
| [FeatureAdvisorTest.java](FeatureAdvisorTest.java) | JUnit test class with 7 local @Test methods. Declaration: `public class FeatureAdvisorTest`. Methods: `createFeatures`, `disableFeatures`, `testAnnotatedFlippingwithalterBean`, `testAnnotatedFlippingwithalterClazz`, `testAnnotatedFlippingifqualifiedimplementationisnotthefirstclassqualifiednameinnaturalordering`, `testAnnotatedFlippingwithalterClazzifqualifiedimplementationisnotthefirstclassqualifiednameinnaturalordering`, `testAlterBeanInvokeThrowInvocationTargetExceptionNull`, `testAlterClazzInvokeThrowInvocationTargetExceptionNull`, `testNamespace`. |

## Change guidance

- Reuse the module test setup and shared contract superclasses; inspect inherited tests as well as local @Test methods.
- Keep referenced XML, SQL, properties, or backend fixtures aligned with test initialization. Integration naming and lifecycle are described in the module/project guides.

## Related project types imported here

| Type | Local consumers |
| --- | --- |
| [DragonRider](../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/DragonRider.java) | `FeatureAdvisorTest` |
| [DragonRiderNameSpaceConstants](../../../../../main/java/org/dragonrider/spring/namespace/DragonRiderNameSpaceConstants.java) | `FeatureAdvisorTest` |
| [GoodbyeService](test/goodbye/GoodbyeService.java) | `FeatureAdvisorTest` |
| [GreetingService](test/greeting/GreetingService.java) | `FeatureAdvisorTest` |
