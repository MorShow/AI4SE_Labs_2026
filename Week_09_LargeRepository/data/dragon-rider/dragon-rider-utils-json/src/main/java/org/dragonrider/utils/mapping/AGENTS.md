<!-- Hierarchical repository guide. Keep paths and responsibilities aligned with the source. -->
# Agent guide: dragon-rider/dragon-rider-utils-json/src/main/java/org/dragonrider/utils/mapping

Bidirectional feature/property/event to JSON-string adapters for storage drivers.

Parent context: [../AGENTS.md](../AGENTS.md). Owning module: [dragon-rider-utils-json](../../../../../../../AGENTS.md). Project overview: [architecture/build guide](../../../../../../../../AGENTS.md).

This is a leaf directory; there are no child directories in the inspected snapshot.

## Direct files

| File | Responsibility and useful details |
| --- | --- |
| [JsonStringEventMapper.java](JsonStringEventMapper.java) | Storage/domain conversion. Declaration: `public class JsonStringEventMapper implements EventMapper<String>`. Methods: `toStore`, `fromStore`. |
| [JsonStringFeatureMapper.java](JsonStringFeatureMapper.java) | Storage/domain conversion. Declaration: `public class JsonStringFeatureMapper implements FeatureMapper < String >`. Methods: `toStore`, `fromStore`. |
| [JsonStringPropertyMapper.java](JsonStringPropertyMapper.java) | Storage/domain conversion. Declaration: `public class JsonStringPropertyMapper implements PropertyMapper< String >`. Methods: `toStore`, `fromStore`. |

## Change guidance

- Follow the existing module extension contracts and reuse its helpers/configuration. Related project types imported here are linked below.

## Related project types imported here

| Type | Local consumers |
| --- | --- |
| [Event](../../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/audit/Event.java) | `JsonStringEventMapper` |
| [Feature](../../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/core/Feature.java) | `JsonStringFeatureMapper`, `JsonStringPropertyMapper` |
| [EventMapper](../../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/mapper/EventMapper.java) | `JsonStringEventMapper` |
| [FeatureMapper](../../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/mapper/FeatureMapper.java) | `JsonStringFeatureMapper` |
| [PropertyMapper](../../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/mapper/PropertyMapper.java) | `JsonStringPropertyMapper` |
| [Property](../../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/property/Property.java) | `JsonStringPropertyMapper` |
| [EventJsonParser](../json/EventJsonParser.java) | `JsonStringEventMapper` |
| [FeatureJsonParser](../json/FeatureJsonParser.java) | `JsonStringFeatureMapper` |
| [PropertyJsonParser](../json/PropertyJsonParser.java) | `JsonStringPropertyMapper` |
