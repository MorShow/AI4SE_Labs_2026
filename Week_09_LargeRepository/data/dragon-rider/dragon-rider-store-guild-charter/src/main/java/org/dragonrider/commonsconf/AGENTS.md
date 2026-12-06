<!-- Hierarchical repository guide. Keep paths and responsibilities aligned with the source. -->
# Agent guide: dragon-rider/dragon-rider-store-guild-charter/src/main/java/org/dragonrider/commonsconf

Backend connection, constants, mapping, or integration types. Apache Commons Configuration bridge: expose configuration as a property store or a property store as Configuration.

Parent context: [../AGENTS.md](../AGENTS.md). Owning module: [dragon-rider-store-guild-charter](../../../../../../AGENTS.md). Project overview: [architecture/build guide](../../../../../../../AGENTS.md).

This is a leaf directory; there are no child directories in the inspected snapshot.

## Direct files

| File | Responsibility and useful details |
| --- | --- |
| [DragonCharter.java](DragonCharter.java) | Exposes a DragonRider property store as Apache Commons Configuration. Methods: `subset`, `containsKey`, `addProperty`, `addPropertyDirect`, `clearProperty`, `clear`, `dragonriderStore`. 27 distinct public/protected method names in total. |
| [PropertyStoreGuildCharter.java](PropertyStoreGuildCharter.java) | Property persistence adapter. Declaration: `public class PropertyStoreGuildCharter extends AbstractPropertyStore`. Methods: `existProperty`, `deleteProperty`, `listPropertyNames`, `createProperty`, `readProperty`, `readAllProperties`, `clear`. 9 distinct public/protected method names in total. |

## Change guidance

- Follow the existing module extension contracts and reuse its helpers/configuration. Related project types imported here are linked below.

## Related project types imported here

| Type | Local consumers |
| --- | --- |
| [InvalidPropertyTypeException](../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/exception/InvalidPropertyTypeException.java) | `DragonCharter` |
| [PropertyAlreadyExistException](../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/exception/PropertyAlreadyExistException.java) | `PropertyStoreGuildCharter` |
| [PropertyNotFoundException](../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/exception/PropertyNotFoundException.java) | `PropertyStoreGuildCharter` |
| [EstateScroll](../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/property/EstateScroll.java) | `PropertyStoreGuildCharter` |
| [Property](../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/property/Property.java) | `DragonCharter`, `PropertyStoreGuildCharter` |
| [AbstractPropertyStore](../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/property/store/AbstractPropertyStore.java) | `PropertyStoreGuildCharter` |
| [InMemoryPropertyStore](../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/property/store/InMemoryPropertyStore.java) | `DragonCharter` |
| [PropertyStore](../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/property/store/PropertyStore.java) | `DragonCharter`, `PropertyStoreGuildCharter` |
| [PropertyFactory](../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/property/util/PropertyFactory.java) | `DragonCharter` |
| [Util](../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/utils/Util.java) | `DragonCharter`, `PropertyStoreGuildCharter` |

## Related test entry points

- [dragon-rider/dragon-rider-store-guild-charter/src/test/java/org/dragonrider/commonsconf/DragonCharterTest.java](../../../../../test/java/org/dragonrider/commonsconf/DragonCharterTest.java).
- [dragon-rider/dragon-rider-store-guild-charter/src/test/java/org/dragonrider/commonsconf/PropertyStoreGuildCharterTest.java](../../../../../test/java/org/dragonrider/commonsconf/PropertyStoreGuildCharterTest.java).
