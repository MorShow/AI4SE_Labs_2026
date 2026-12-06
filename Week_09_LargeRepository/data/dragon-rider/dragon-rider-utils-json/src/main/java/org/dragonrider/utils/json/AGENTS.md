<!-- Hierarchical repository guide. Keep paths and responsibilities aligned with the source. -->
# Agent guide: dragon-rider/dragon-rider-utils-json/src/main/java/org/dragonrider/utils/json

Jackson ObjectMapper customization and feature/property/event JSON parsing, including arrays and strategy metadata.

Parent context: [../AGENTS.md](../AGENTS.md). Owning module: [dragon-rider-utils-json](../../../../../../../AGENTS.md). Project overview: [architecture/build guide](../../../../../../../../AGENTS.md).

This is a leaf directory; there are no child directories in the inspected snapshot.

## Direct files

| File | Responsibility and useful details |
| --- | --- |
| [DragonRiderCustomObjectMapper.java](DragonRiderCustomObjectMapper.java) | Jackson mapper customized for the project JSON representations. |
| [EventJsonParser.java](EventJsonParser.java) | Jackson JSON parsing/serialization for event values. Methods: `parseEvent`, `eventArrayToJson`, `parseEventArray`. Empty or null-only bodies include `if`; inspect whether they are intentional no-ops or unfinished operations. |
| [FeatureJsonParser.java](FeatureJsonParser.java) | Jackson JSON parsing/serialization for feature values. Methods: `parseFeature`, `parsePermissions`, `featureArrayToJson`, `parseFlipStrategyAsJson`, `parseFlipStrategy`, `parseFeatureArray`. Empty or null-only bodies include `if`; inspect whether they are intentional no-ops or unfinished operations. |
| [package-info.java](package-info.java) | Package declaration/documentation; no executable class is declared. |
| [PropertyJsonParser.java](PropertyJsonParser.java) | Jackson JSON parsing/serialization for property values. Methods: `parseProperty`, `parsePropertyArray`, `parsePropertyMap`. Empty or null-only bodies include `if`; inspect whether they are intentional no-ops or unfinished operations. |

## Change guidance

- Follow the existing module extension contracts and reuse its helpers/configuration. Related project types imported here are linked below.

## Related project types imported here

| Type | Local consumers |
| --- | --- |
| [Event](../../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/audit/Event.java) | `EventJsonParser` |
| [Feature](../../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/core/Feature.java) | `FeatureJsonParser`, `PropertyJsonParser` |
| [ToggleDoctrine](../../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/core/ToggleDoctrine.java) | `FeatureJsonParser` |
| [Property](../../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/property/Property.java) | `FeatureJsonParser`, `PropertyJsonParser` |
| [PropertyFactory](../../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/property/util/PropertyFactory.java) | `FeatureJsonParser`, `PropertyJsonParser` |
| [PropertyJsonBean](../../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/property/util/PropertyJsonBean.java) | `PropertyJsonParser` |
| [MappingUtil](../../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/utils/MappingUtil.java) | `FeatureJsonParser` |

## Related test entry points

- [dragon-rider/dragon-rider-utils-json/src/test/java/org/dragonrider/utils/json/EventJsonParserTest.java](../../../../../../test/java/org/dragonrider/utils/json/EventJsonParserTest.java).
- [dragon-rider/dragon-rider-utils-json/src/test/java/org/dragonrider/utils/json/FeatureJsonParserTest.java](../../../../../../test/java/org/dragonrider/utils/json/FeatureJsonParserTest.java).
- [dragon-rider/dragon-rider-utils-json/src/test/java/org/dragonrider/utils/json/PropertyJsonParserTest.java](../../../../../../test/java/org/dragonrider/utils/json/PropertyJsonParserTest.java).
