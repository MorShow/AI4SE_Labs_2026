<!-- Hierarchical repository guide. Keep paths and responsibilities aligned with the source. -->
# Agent guide: dragon-rider/dragon-rider-store-shaman-scroll-v3/src/main/java/org/dragonrider/mongo/mapper

Backend-specific feature/property/event conversion and document/row mapping. MongoDB driver v3 document builders and mappers, feature/property/event stores, and Fongo-backed tests.

Parent context: [../AGENTS.md](../AGENTS.md). Owning module: [dragon-rider-store-shaman-scroll-v3](../../../../../../../AGENTS.md). Project overview: [architecture/build guide](../../../../../../../../AGENTS.md).

This is a leaf directory; there are no child directories in the inspected snapshot.

## Direct files

| File | Responsibility and useful details |
| --- | --- |
| [FeatureDocumentBuilder.java](FeatureDocumentBuilder.java) | Builds BSON documents representing feature data. Methods: `addFeatUid`, `addEnable`, `addDescription`, `addStrategy`, `addExpression`, `addGroupName`, `addRoles`, `addCustomProperties`, `build`. 16 distinct public/protected method names in total. |
| [MongoEventMapper.java](MongoEventMapper.java) | Storage/domain conversion. Declaration: `public class MongoEventMapper implements EventMapper< Document >`. Methods: `toStore`, `fromStore`. |
| [MongoFeatureMapper.java](MongoFeatureMapper.java) | Storage/domain conversion. Declaration: `public class MongoFeatureMapper implements FeatureMapper<Document>`. Methods: `fromStore`, `toStore`. |
| [MongoPropertyMapper.java](MongoPropertyMapper.java) | Storage/domain conversion. Declaration: `public class MongoPropertyMapper implements PropertyMapper<Document>`. Methods: `toStore`, `fromStore`. |
| [package-info.java](package-info.java) | Package declaration/documentation; no executable class is declared. |
| [PropertyDocumentBuilder.java](PropertyDocumentBuilder.java) | Builds BSON documents representing property data. Methods: `addName`, `addDescription`, `addType`, `addValue`, `addFixedValues`, `build`. 11 distinct public/protected method names in total. |

## Change guidance

- Preserve the core persistence contract and representation shape for feature permissions, groups, strategies, and custom properties.
- Use existing adapter contract suites from dragon-rider-test. Inspect stub/null-return paths before relying on an operation.

## Related project types imported here

| Type | Local consumers |
| --- | --- |
| [Event](../../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/audit/Event.java) | `MongoEventMapper` |
| [Feature](../../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/core/Feature.java) | `MongoFeatureMapper` |
| [ToggleDoctrine](../../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/core/ToggleDoctrine.java) | `MongoFeatureMapper` |
| [EventMapper](../../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/mapper/EventMapper.java) | `MongoEventMapper` |
| [FeatureMapper](../../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/mapper/FeatureMapper.java) | `MongoFeatureMapper` |
| [PropertyMapper](../../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/mapper/PropertyMapper.java) | `MongoPropertyMapper` |
| [Property](../../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/property/Property.java) | `MongoFeatureMapper`, `MongoPropertyMapper` |
| [PropertyJsonBean](../../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/property/util/PropertyJsonBean.java) | `MongoPropertyMapper` |
| [JsonUtils](../../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/utils/JsonUtils.java) | `MongoFeatureMapper` |
| [MappingUtil](../../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/utils/MappingUtil.java) | `MongoFeatureMapper` |
