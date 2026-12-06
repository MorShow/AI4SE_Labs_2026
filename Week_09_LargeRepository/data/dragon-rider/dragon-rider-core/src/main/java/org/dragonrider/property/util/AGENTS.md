<!-- Hierarchical repository guide. Keep paths and responsibilities aligned with the source. -->
# Agent guide: dragon-rider/dragon-rider-core/src/main/java/org/dragonrider/property/util

Property construction from type/name/value and an intermediate JSON property representation.

Parent context: [../AGENTS.md](../AGENTS.md). Owning module: [dragon-rider-core](../../../../../../../AGENTS.md). Project overview: [architecture/build guide](../../../../../../../../AGENTS.md).

This is a leaf directory; there are no child directories in the inspected snapshot.

## Direct files

| File | Responsibility and useful details |
| --- | --- |
| [package-info.java](package-info.java) | Package declaration/documentation; no executable class is declared. |
| [PropertyFactory.java](PropertyFactory.java) | Constructs typed properties from type identifiers, names, values, and fixed-value metadata. Methods: `createProperty`. |
| [PropertyJsonBean.java](PropertyJsonBean.java) | Intermediate JSON property representation that can construct a typed Property. Methods: `addFixedValue`, `asProperty`, `asJson`. 4 distinct public/protected method names in total. |

## Change guidance

- Follow the existing module extension contracts and reuse its helpers/configuration. Related project types imported here are linked below.

## Related project types imported here

| Type | Local consumers |
| --- | --- |
| [BasePropertyBean](../BasePropertyBean.java) | `PropertyJsonBean` |
| [EstateScroll](../EstateScroll.java) | `PropertyFactory` |
| [Property](../Property.java) | `PropertyFactory`, `PropertyJsonBean` |
| [PropertyBigDecimal](../PropertyBigDecimal.java) | `PropertyFactory` |
| [PropertyBigInteger](../PropertyBigInteger.java) | `PropertyFactory` |
| [PropertyBoolean](../PropertyBoolean.java) | `PropertyFactory` |
| [PropertyByte](../PropertyByte.java) | `PropertyFactory` |
| [PropertyCalendar](../PropertyCalendar.java) | `PropertyFactory` |
| [PropertyDate](../PropertyDate.java) | `PropertyFactory` |
| [PropertyDouble](../PropertyDouble.java) | `PropertyFactory` |
| [PropertyFloat](../PropertyFloat.java) | `PropertyFactory` |
| [PropertyInt](../PropertyInt.java) | `PropertyFactory` |
| [PropertyLogLevel](../PropertyLogLevel.java) | `PropertyFactory` |
| [PropertyLong](../PropertyLong.java) | `PropertyFactory` |
| [PropertyShort](../PropertyShort.java) | `PropertyFactory` |
| [Util](../../utils/Util.java) | `PropertyFactory` |

## Related test entry points

- [dragon-rider/dragon-rider-core/src/test/java/org/dragonrider/test/property/PropertyFactoryTest.java](../../../../../../test/java/org/dragonrider/test/property/PropertyFactoryTest.java).
