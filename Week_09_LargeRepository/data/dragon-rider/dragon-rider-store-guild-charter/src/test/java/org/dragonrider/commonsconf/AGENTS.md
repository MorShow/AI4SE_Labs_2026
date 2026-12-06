<!-- Hierarchical repository guide. Keep paths and responsibilities aligned with the source. -->
# Agent guide: dragon-rider/dragon-rider-store-guild-charter/src/test/java/org/dragonrider/commonsconf

Test package and support fixtures for apache Commons Configuration bridge: expose configuration as a property store or a property store as Configuration.

Parent context: [../AGENTS.md](../AGENTS.md). Owning module: [dragon-rider-store-guild-charter](../../../../../../AGENTS.md). Project overview: [architecture/build guide](../../../../../../../AGENTS.md).

This is a leaf directory; there are no child directories in the inspected snapshot.

## Direct files

| File | Responsibility and useful details |
| --- | --- |
| [DragonCharterTest.java](DragonCharterTest.java) | JUnit test class with 45 local @Test methods. Declaration: `public class DragonCharterTest`. Methods: `initCommonsConfWithDragonRider`, `testSubSet`, `testgetPropertiesByKey`, `testNullValues`, `testAddProperty`, `testAddPropertyDirect`, `testSetPropertyOK`, `testSetPropertyKO`, `testClearProperty`, `testClear`. 46 distinct public/protected method names in total. |
| [GuildCharterWithPropertyStoreTest.java](GuildCharterWithPropertyStoreTest.java) | JUnit test class with 1 local @Test method. Declaration: `public class GuildCharterWithPropertyStoreTest`. Methods: `initCommonsConfWithDragonRider`, `readPropertyInCommonsConfFromDragonRider`. |
| [PropertyStoreGuildCharterTest.java](PropertyStoreGuildCharterTest.java) | JUnit test class with 6 local @Test methods. Declaration: `public class PropertyStoreGuildCharterTest extends PropertyStoreTestSupport`. Methods: `initPropertyStore`, `initializationOK`, `initializationKO`, `updateKOInvalidValue`, `updateOKProperties`, `readOKFixed`, `updateOK`. Empty or null-only bodies include `catch`; inspect whether they are intentional no-ops or unfinished operations. |

## Change guidance

- Reuse the module test setup and shared contract superclasses; inspect inherited tests as well as local @Test methods.
- Keep referenced XML, SQL, properties, or backend fixtures aligned with test initialization. Integration naming and lifecycle are described in the module/project guides.

## Related project types imported here

| Type | Local consumers |
| --- | --- |
| [InvalidPropertyTypeException](../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/exception/InvalidPropertyTypeException.java) | `DragonCharterTest` |
| [PropertyNotFoundException](../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/exception/PropertyNotFoundException.java) | `DragonCharterTest` |
| [Property](../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/property/Property.java) | `PropertyStoreGuildCharterTest` |
| [PropertyLogLevel](../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/property/PropertyLogLevel.java) | `PropertyStoreGuildCharterTest` |
| [InMemoryPropertyStore](../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/property/store/InMemoryPropertyStore.java) | `DragonCharterTest`, `GuildCharterWithPropertyStoreTest` |
| [PropertyStore](../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/property/store/PropertyStore.java) | `DragonCharterTest`, `PropertyStoreGuildCharterTest` |
| [Util](../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/utils/Util.java) | `DragonCharterTest` |
| [PropertyStoreTestSupport](../../../../../../../dragon-rider-test/src/main/java/org/dragonrider/test/propertystore/PropertyStoreTestSupport.java) | `PropertyStoreGuildCharterTest` |
