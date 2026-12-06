<!-- Hierarchical repository guide. Keep paths and responsibilities aligned with the source. -->
# Agent guide: dragon-rider/dragon-rider-utils-json/src/test/java/org/dragonrider/utils/json

Test package and support fixtures for jackson parsing and serialization for features, properties, and audit events, plus JSON string mappers for storage adapters.

Parent context: [../AGENTS.md](../AGENTS.md). Owning module: [dragon-rider-utils-json](../../../../../../../AGENTS.md). Project overview: [architecture/build guide](../../../../../../../../AGENTS.md).

This is a leaf directory; there are no child directories in the inspected snapshot.

## Direct files

| File | Responsibility and useful details |
| --- | --- |
| [CustomObjectMapperTest.java](CustomObjectMapperTest.java) | JUnit test class with 1 local @Test method. Declaration: `public class CustomObjectMapperTest`. Methods: `init`. |
| [EventJsonParserTest.java](EventJsonParserTest.java) | JUnit test class with 7 local @Test methods. Declaration: `public class EventJsonParserTest`. Methods: `testMarshaling`, `toJson`, `listAllPermissions`, `testArrays`, `testInit`, `testInvalidJsonGetIllegalArgument`, `testSerialisation`, `testparseEventArrayError`, `testparseFeatureArrayEmpty`. 11 distinct public/protected method names in total. |
| [FeatureJsonParserTest.java](FeatureJsonParserTest.java) | JUnit test class with 9 local @Test methods. Declaration: `public class FeatureJsonParserTest`. Methods: `testMarshaling`, `testArrays`, `testInit`, `testInvalidJsonGetIllegalArgument`, `testSerialisation`, `testParseFlipStrategyAsJson`, `testParseFlipStrategyAsJsonError`, `testparseFeatureArrayError`, `testparseFeatureArrayEmpty`. |
| [PropertyJsonParserTest.java](PropertyJsonParserTest.java) | JUnit test class with 4 local @Test methods. Declaration: `public class PropertyJsonParserTest`. Methods: `testInit`, `testParsePropertyEmpty`, `testParsePropertyError`, `testFull`. |

## Change guidance

- Reuse the module test setup and shared contract superclasses; inspect inherited tests as well as local @Test methods.
- Keep referenced XML, SQL, properties, or backend fixtures aligned with test initialization. Integration naming and lifecycle are described in the module/project guides.

## Related project types imported here

| Type | Local consumers |
| --- | --- |
| [DragonRider](../../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/DragonRider.java) | `EventJsonParserTest`, `FeatureJsonParserTest` |
| [Event](../../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/audit/Event.java) | `EventJsonParserTest` |
| [EventBuilder](../../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/audit/EventBuilder.java) | `EventJsonParserTest` |
| [Feature](../../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/core/Feature.java) | `FeatureJsonParserTest` |
| [Property](../../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/property/Property.java) | `FeatureJsonParserTest`, `PropertyJsonParserTest` |
| [PropertyJsonBean](../../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/property/util/PropertyJsonBean.java) | `FeatureJsonParserTest` |
| [AuthorizationsManager](../../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/security/AuthorizationsManager.java) | `EventJsonParserTest` |
| [Util](../../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/utils/Util.java) | `EventJsonParserTest`, `FeatureJsonParserTest`, `PropertyJsonParserTest` |
