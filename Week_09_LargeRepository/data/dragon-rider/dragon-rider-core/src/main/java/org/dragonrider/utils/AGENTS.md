<!-- Hierarchical repository guide. Keep paths and responsibilities aligned with the source. -->
# Agent guide: dragon-rider/dragon-rider-core/src/main/java/org/dragonrider/utils

Shared argument validation, I/O, JDBC, JSON, reflection mapping, time, optional-value, and Java constants source-generation helpers.

Parent context: [../AGENTS.md](../AGENTS.md). Owning module: [dragon-rider-core](../../../../../../AGENTS.md). Project overview: [architecture/build guide](../../../../../../../AGENTS.md).

This is a leaf directory; there are no child directories in the inspected snapshot.

## Direct files

| File | Responsibility and useful details |
| --- | --- |
| [GeneratorUtils.java](GeneratorUtils.java) | Generates and exports a Java constants interface from the configured feature identifiers. Methods: `generateInterfaceConstantsSource`, `exportInterfaceConstants`, `generateInterfaceConstantFile`. |
| [IOUtil.java](IOUtil.java) | Shared stream/resource I/O and close/load helpers. Methods: `resolveHostName`. 3 distinct public/protected method names in total. |
| [JdbcUtils.java](JdbcUtils.java) | Shared JDBC resource and database access helpers. Methods: `executeUpdate`, `buildStatement`, `closeResultSet`, `closeStatement`, `closeConnection`, `rollback`. 7 distinct public/protected method names in total. |
| [JsonUtils.java](JsonUtils.java) | Core JSON string construction and escaping for domain/configuration representations. Methods: `valueAsJson`, `collectionAsJson`, `mapAsJson`, `cacheJson`, `permissionsAsJson`, `toggledoctrineAsJson`, `customPropertiesAsJson`. |
| [MappingUtil.java](MappingUtil.java) | Converts textual/maps/collections and supports reflection-based type mapping. Methods: `mapPropertyType`, `mapSimpleType`, `fromMap`, `toMap`, `instanceToggleDoctrine`. 6 distinct public/protected method names in total. Source includes TODO/FIXME notes. |
| [OptionalEx.java](OptionalEx.java) | Optional-value helper used by core utility code. Methods: `orElse`, `ifPresent`. |
| [package-info.java](package-info.java) | Package declaration/documentation; no executable class is declared. |
| [TimeUtils.java](TimeUtils.java) | Shared date/time and time-slot calculations. Methods: `getTodayMidnightTime`, `getTomorrowMidnightTime`. |
| [Util.java](Util.java) | Common validation and assertion helpers used by store and domain operations. Methods: `hasLength`, `assertTrue`, `assertNull`, `assertEvent`, `assertNotNull`, `assertHasLength`, `assertNotEmpty`, `assertParamHasLength`, `assertParamHasNotNull`, `list`. 25 distinct public/protected method names in total. |

## Change guidance

- Follow the existing module extension contracts and reuse its helpers/configuration. Related project types imported here are linked below.

## Related project types imported here

| Type | Local consumers |
| --- | --- |
| [DragonRider](../DragonRider.java) | `GeneratorUtils` |
| [Event](../audit/Event.java) | `Util` |
| [DragonRiderCacheProxy](../cache/DragonRiderCacheProxy.java) | `JsonUtils` |
| [Feature](../core/Feature.java) | `GeneratorUtils` |
| [ToggleDoctrine](../core/ToggleDoctrine.java) | `JsonUtils`, `MappingUtil` |
| [FeatureAccessException](../exception/FeatureAccessException.java) | `JdbcUtils`, `MappingUtil` |
| [EstateScroll](../property/EstateScroll.java) | `MappingUtil` |
| [Property](../property/Property.java) | `GeneratorUtils`, `JsonUtils` |
| [PropertyBigDecimal](../property/PropertyBigDecimal.java) | `MappingUtil` |
| [PropertyBigInteger](../property/PropertyBigInteger.java) | `MappingUtil` |
| [PropertyBoolean](../property/PropertyBoolean.java) | `MappingUtil` |
| [PropertyByte](../property/PropertyByte.java) | `MappingUtil` |
| [PropertyCalendar](../property/PropertyCalendar.java) | `MappingUtil` |
| [PropertyDate](../property/PropertyDate.java) | `MappingUtil` |
| [PropertyDouble](../property/PropertyDouble.java) | `MappingUtil` |
| [PropertyFloat](../property/PropertyFloat.java) | `MappingUtil` |
| [PropertyInt](../property/PropertyInt.java) | `MappingUtil` |
| [PropertyLogLevel](../property/PropertyLogLevel.java) | `MappingUtil` |

Additional local dependencies are visible in the Java import lists.

## Related test entry points

- [dragon-rider/dragon-rider-core/src/test/java/org/dragonrider/test/parser/ParameterUtilsTest.java](../../../../../test/java/org/dragonrider/test/parser/ParameterUtilsTest.java).
- [dragon-rider/dragon-rider-core/src/test/java/org/dragonrider/test/utils/GenerationUtilTest.java](../../../../../test/java/org/dragonrider/test/utils/GenerationUtilTest.java).
- [dragon-rider/dragon-rider-core/src/test/java/org/dragonrider/test/utils/IOUtilsTest.java](../../../../../test/java/org/dragonrider/test/utils/IOUtilsTest.java).
- [dragon-rider/dragon-rider-core/src/test/java/org/dragonrider/test/utils/MappingUtilsTest.java](../../../../../test/java/org/dragonrider/test/utils/MappingUtilsTest.java).
- [dragon-rider/dragon-rider-core/src/test/java/org/dragonrider/test/utils/UtilTest.java](../../../../../test/java/org/dragonrider/test/utils/UtilTest.java).
