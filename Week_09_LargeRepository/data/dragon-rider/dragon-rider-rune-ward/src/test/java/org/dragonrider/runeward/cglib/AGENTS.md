<!-- Hierarchical repository guide. Keep paths and responsibilities aligned with the source. -->
# Agent guide: dragon-rider/dragon-rider-rune-ward/src/test/java/org/dragonrider/runeward/cglib

Test package for CGLIB-backed Spring proxy behavior in dragon-rider-rune-ward.

Parent context: [../AGENTS.md](../AGENTS.md). Owning module: [dragon-rider-rune-ward](../../../../../../../AGENTS.md). Project overview: [architecture/build guide](../../../../../../../../AGENTS.md).

This is a leaf directory; there are no child directories in the inspected snapshot.

## Direct files

| File | Responsibility and useful details |
| --- | --- |
| [Aspect.java](Aspect.java) | Test fixture, example, or helper used by this module tests. Declaration: `public class Aspect`. Methods: `aroundRestService`. |
| [AspectConfiguration.java](AspectConfiguration.java) | Test fixture, example, or helper used by this module tests. Declaration: `public class AspectConfiguration`. No locally declared members; behavior may be inherited or annotation-based. |
| [FeatureAdvisorCGLIBTest.java](FeatureAdvisorCGLIBTest.java) | JUnit test class with 8 local @Test methods. Declaration: `public class FeatureAdvisorCGLIBTest`. Methods: `createFeatures`, `disableFeatures`, `testAnnotatedFlippingwithalterBean`, `testAnnotatedFlippingwithalterClazz`, `testAnnotatedFlippingifqualifiedimplementationisnotthefirstclassqualifiednameinnaturalordering`, `testAnnotatedFlippingwithalterClazzifqualifiedimplementationisnotthefirstclassqualifiednameinnaturalordering`, `testAlterBeanInvokeThrowInvocationTargetExceptionNull`, `testAlterClazzInvokeThrowInvocationTargetExceptionNull`, `testNamespace`, `testWholeClassFlipping`. |

## Change guidance

- Reuse the module test setup and shared contract superclasses; inspect inherited tests as well as local @Test methods.
- Keep referenced XML, SQL, properties, or backend fixtures aligned with test initialization. Integration naming and lifecycle are described in the module/project guides.

## Related project types imported here

| Type | Local consumers |
| --- | --- |
| [DragonRider](../../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/DragonRider.java) | `FeatureAdvisorCGLIBTest` |
| [DragonRiderNameSpaceConstants](../../../../../../main/java/org/dragonrider/spring/namespace/DragonRiderNameSpaceConstants.java) | `FeatureAdvisorCGLIBTest` |
| [GoodbyeService](../test/goodbye/GoodbyeService.java) | `FeatureAdvisorCGLIBTest` |
| [GreetingService](../test/greeting/GreetingService.java) | `FeatureAdvisorCGLIBTest` |
| [WholeClassFlipping](../test/wholeclass/WholeClassFlipping.java) | `FeatureAdvisorCGLIBTest` |
