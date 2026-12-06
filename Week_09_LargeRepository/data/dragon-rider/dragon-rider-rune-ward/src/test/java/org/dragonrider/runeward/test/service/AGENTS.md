<!-- Hierarchical repository guide. Keep paths and responsibilities aligned with the source. -->
# Agent guide: dragon-rider/dragon-rider-rune-ward/src/test/java/org/dragonrider/runeward/test/service

Test package for service/repository stereotypes and feature-based delegation in dragon-rider-rune-ward.

Parent context: [../AGENTS.md](../AGENTS.md). Owning module: [dragon-rider-rune-ward](../../../../../../../../AGENTS.md). Project overview: [architecture/build guide](../../../../../../../../../AGENTS.md).

This is a leaf directory; there are no child directories in the inspected snapshot.

## Direct files

| File | Responsibility and useful details |
| --- | --- |
| [FlippingRepositoryEnglish.java](FlippingRepositoryEnglish.java) | Test fixture, example, or helper used by this module tests. Declaration: `public class FlippingRepositoryEnglish implements FlippingRepositoryStereotype`. Methods: `hello1`, `hello2`. |
| [FlippingRepositoryFrench.java](FlippingRepositoryFrench.java) | Test fixture, example, or helper used by this module tests. Declaration: `public class FlippingRepositoryFrench implements FlippingRepositoryStereotype`. Methods: `hello1`, `hello2`. |
| [FlippingRepositoryStereotype.java](FlippingRepositoryStereotype.java) | Test fixture, example, or helper used by this module tests. Declaration: `public interface FlippingRepositoryStereotype`. Methods: `hello1`, `hello2`. |
| [FlippingRepositoryTest.java](FlippingRepositoryTest.java) | JUnit test class with 1 local @Test method. Declaration: `public class FlippingRepositoryTest`. Methods: `testRUNEWARDClass`, `disable`. |
| [FlippingServiceEnglish.java](FlippingServiceEnglish.java) | Test fixture, example, or helper used by this module tests. Declaration: `public class FlippingServiceEnglish implements FlippingServiceStereotype`. Methods: `hello1`, `hello2`. |
| [FlippingServiceFrench.java](FlippingServiceFrench.java) | Test fixture, example, or helper used by this module tests. Declaration: `public class FlippingServiceFrench implements FlippingServiceStereotype`. Methods: `hello1`, `hello2`. |
| [FlippingServiceStereotype.java](FlippingServiceStereotype.java) | Test fixture, example, or helper used by this module tests. Declaration: `public interface FlippingServiceStereotype`. Methods: `hello1`, `hello2`. |
| [FlippingServiceTest.java](FlippingServiceTest.java) | JUnit test class with 1 local @Test method. Declaration: `public class FlippingServiceTest`. Methods: `testRUNEWARDClass`, `disable`. |
| [package-info.java](package-info.java) | Package declaration/documentation; no executable class is declared. Source includes TODO/FIXME notes. |

## Change guidance

- Reuse the module test setup and shared contract superclasses; inspect inherited tests as well as local @Test methods.
- Keep referenced XML, SQL, properties, or backend fixtures aligned with test initialization. Integration naming and lifecycle are described in the module/project guides.

## Related project types imported here

| Type | Local consumers |
| --- | --- |
| [DragonRider](../../../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/DragonRider.java) | `FlippingRepositoryTest`, `FlippingServiceTest` |
| [Flip](../../../../../../../main/java/org/dragonrider/runeward/Flip.java) | `FlippingRepositoryStereotype`, `FlippingServiceStereotype` |
