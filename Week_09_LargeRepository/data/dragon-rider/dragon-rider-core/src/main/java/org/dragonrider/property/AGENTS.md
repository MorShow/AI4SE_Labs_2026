<!-- Hierarchical repository guide. Keep paths and responsibilities aligned with the source. -->
# Agent guide: dragon-rider/dragon-rider-core/src/main/java/org/dragonrider/property

Typed runtime properties, validation/fixed-value metadata, scalar conversions, and the EstateScroll string property.

Parent context: [../AGENTS.md](../AGENTS.md). Owning module: [dragon-rider-core](../../../../../../AGENTS.md). Project overview: [architecture/build guide](../../../../../../../AGENTS.md).

## Immediate subdirectories

| Child guide | Responsibility | Original files below |
| --- | --- | ---: |
| [multi/](multi/AGENTS.md) | Abstract collection-valued properties implementing list, set, map, and shared multivalue behavior. | 5 |
| [store/](store/AGENTS.md) | PropertyStore CRUD contract and abstract, in-memory, and EstateLedger JDBC implementations with ResultSet mapping. | 6 |
| [util/](util/AGENTS.md) | Property construction from type/name/value and an intermediate JSON property representation. | 3 |

## Direct files

| File | Responsibility and useful details |
| --- | --- |
| [BasePropertyBean.java](BasePropertyBean.java) | Property metadata representation: name, description, type, value, and fixed values. Methods: `getName`, `setName`, `getDescription`, `setDescription`, `getType`, `setType`, `getValue`, `setValue`, `getFixedValues`, `setFixedValues`. |
| [EstateScroll.java](EstateScroll.java) | String-valued property implementation. Methods: `fromString`. |
| [package-info.java](package-info.java) | Package declaration/documentation; no executable class is declared. |
| [Property.java](Property.java) | Generic typed property abstraction with string conversion, fixed-value validation, and metadata. Methods: `add2FixedValueFromString`, `add2FixedValue`, `fromString`, `parameterizedType`, `asString`, `asInt`, `asDouble`, `asBoolean`, `toJson`. 23 distinct public/protected method names in total. Empty or null-only bodies include `if`; inspect whether they are intentional no-ops or unfinished operations. |
| [PropertyBigDecimal.java](PropertyBigDecimal.java) | Typed property implementation for BigDecimal values and string conversion. Methods: `fromString`. |
| [PropertyBigInteger.java](PropertyBigInteger.java) | Typed property implementation for BigInteger values and string conversion. Methods: `fromString`. |
| [PropertyBoolean.java](PropertyBoolean.java) | Typed property implementation for Boolean values and string conversion. Methods: `fromString`. |
| [PropertyByte.java](PropertyByte.java) | Typed property implementation for Byte values and string conversion. Methods: `fromString`. |
| [PropertyCalendar.java](PropertyCalendar.java) | Typed property implementation for Calendar values and string conversion. Methods: `fromString`, `asString`. Empty or null-only bodies include `if`; inspect whether they are intentional no-ops or unfinished operations. |
| [PropertyClass.java](PropertyClass.java) | Typed property implementation for Class values and string conversion. Methods: `fromString`, `asString`. Empty or null-only bodies include `if`; inspect whether they are intentional no-ops or unfinished operations. |
| [PropertyDate.java](PropertyDate.java) | Typed property implementation for Date values and string conversion. Methods: `fromString`, `asString`. Empty or null-only bodies include `if`; inspect whether they are intentional no-ops or unfinished operations. |
| [PropertyDouble.java](PropertyDouble.java) | Typed property implementation for Double values and string conversion. Methods: `fromString`. |
| [PropertyFloat.java](PropertyFloat.java) | Typed property implementation for Float values and string conversion. Methods: `fromString`. |
| [PropertyInstant.java](PropertyInstant.java) | Typed property implementation for Instant values and string conversion. Methods: `toLocalDateTime`, `asString`, `fromString`. 5 distinct public/protected method names in total. |
| [PropertyInt.java](PropertyInt.java) | Typed property implementation for Int values and string conversion. Methods: `fromString`. |
| [PropertyLocalDateTime.java](PropertyLocalDateTime.java) | Typed property implementation for LocalDateTime values and string conversion. Methods: `asString`, `fromString`. |
| [PropertyLogLevel.java](PropertyLogLevel.java) | Typed property implementation for LogLevel values and string conversion. Methods: `fromString`, `trace`, `debug`, `info`, `warn`, `error`, `fatal`. |
| [PropertyLong.java](PropertyLong.java) | Typed property implementation for Long values and string conversion. Methods: `fromString`. |
| [PropertyShort.java](PropertyShort.java) | Typed property implementation for Short values and string conversion. Methods: `fromString`. |

## Change guidance

- Follow the existing module extension contracts and reuse its helpers/configuration. Related project types imported here are linked below.

## Related project types imported here

| Type | Local consumers |
| --- | --- |
| [InvalidPropertyTypeException](../exception/InvalidPropertyTypeException.java) | `PropertyBigDecimal`, `PropertyBigInteger`, `PropertyBoolean`, `PropertyByte`, `PropertyDouble`, `PropertyFloat`, `PropertyInt`, `PropertyLong`, `PropertyShort` |
| [PropertyJsonBean](util/PropertyJsonBean.java) | `Property` |
| [Util](../utils/Util.java) | `Property` |

## Related test entry points

- [dragon-rider/dragon-rider-core/src/test/java/org/dragonrider/lab/ConditionalProperty.java](../../../../../test/java/org/dragonrider/lab/ConditionalProperty.java).
- [dragon-rider/dragon-rider-core/src/test/java/org/dragonrider/lab/PropertyEvaluationStrategy.java](../../../../../test/java/org/dragonrider/lab/PropertyEvaluationStrategy.java).
- [dragon-rider/dragon-rider-core/src/test/java/org/dragonrider/lab/PropertyExecutionContext.java](../../../../../test/java/org/dragonrider/lab/PropertyExecutionContext.java).
- [dragon-rider/dragon-rider-core/src/test/java/org/dragonrider/lab/PropertyFeature.java](../../../../../test/java/org/dragonrider/lab/PropertyFeature.java).
- [dragon-rider/dragon-rider-core/src/test/java/org/dragonrider/lab/RelicVaultOverPropertyStore.java](../../../../../test/java/org/dragonrider/lab/RelicVaultOverPropertyStore.java).
- [dragon-rider/dragon-rider-core/src/test/java/org/dragonrider/test/audit/PropertyStoreAuditProxyTest.java](../../../../../test/java/org/dragonrider/test/audit/PropertyStoreAuditProxyTest.java).
- [dragon-rider/dragon-rider-core/src/test/java/org/dragonrider/test/property/AbstractPropertyStoreJunitTest.java](../../../../../test/java/org/dragonrider/test/property/AbstractPropertyStoreJunitTest.java).
- [dragon-rider/dragon-rider-core/src/test/java/org/dragonrider/test/property/MultiValuedPropertyTest.java](../../../../../test/java/org/dragonrider/test/property/MultiValuedPropertyTest.java).

Further tests reference these types; search the source names and inspect inherited contract suites for complete coverage.
