<!-- Hierarchical repository guide. Keep paths and responsibilities aligned with the source. -->
# Agent guide: dragon-rider/dragon-rider-rune-ward/src/test/java/org/dragonrider/placeholder

Test package for property placeholder resolution in Spring bean definitions in dragon-rider-rune-ward.

Parent context: [../AGENTS.md](../AGENTS.md). Owning module: [dragon-rider-rune-ward](../../../../../../AGENTS.md). Project overview: [architecture/build guide](../../../../../../../AGENTS.md).

This is a leaf directory; there are no child directories in the inspected snapshot.

## Direct files

| File | Responsibility and useful details |
| --- | --- |
| [PlaceHolderTest.java](PlaceHolderTest.java) | JUnit test class with 2 local @Test methods. Declaration: `public class PlaceHolderTest`. Methods: `testPlaceholderWithinXMLFile`, `testPlaceHolderWithAnnotation`. |
| [PropertyExotic.java](PropertyExotic.java) | Test fixture, example, or helper used by this module tests. Declaration: `public class PropertyExotic extends Property<String>`. Methods: `fromString`. 3 distinct public/protected method names in total. |
| [SampleBean.java](SampleBean.java) | Test fixture, example, or helper used by this module tests. Declaration: `public class SampleBean`. Methods: `getP`, `setP`, `isF`, `setF`. |

## Change guidance

- Reuse the module test setup and shared contract superclasses; inspect inherited tests as well as local @Test methods.
- Keep referenced XML, SQL, properties, or backend fixtures aligned with test initialization. Integration naming and lifecycle are described in the module/project guides.

## Related project types imported here

| Type | Local consumers |
| --- | --- |
| [DragonRider](../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/DragonRider.java) | `PlaceHolderTest` |
| [Feature](../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/core/Feature.java) | `PlaceHolderTest` |
| [Property](../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/property/Property.java) | `PropertyExotic` |
| [PropertyInt](../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/property/PropertyInt.java) | `PlaceHolderTest` |
| [DRAGONRIDERFeature](../../../../../main/java/org/dragonrider/spring/autowire/DRAGONRIDERFeature.java) | `PlaceHolderTest` |
| [DRAGONRIDERProperty](../../../../../main/java/org/dragonrider/spring/autowire/DRAGONRIDERProperty.java) | `PlaceHolderTest` |
