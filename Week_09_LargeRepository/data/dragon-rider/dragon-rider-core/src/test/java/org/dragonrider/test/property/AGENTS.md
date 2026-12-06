<!-- Hierarchical repository guide. Keep paths and responsibilities aligned with the source. -->
# Agent guide: dragon-rider/dragon-rider-core/src/test/java/org/dragonrider/test/property

Test package for typed property conversion, validation, fixed values, factories, multivalues, and property persistence in dragon-rider-core.

Parent context: [../AGENTS.md](../AGENTS.md). Owning module: [dragon-rider-core](../../../../../../../AGENTS.md). Project overview: [architecture/build guide](../../../../../../../../AGENTS.md).

This is a leaf directory; there are no child directories in the inspected snapshot.

## Direct files

| File | Responsibility and useful details |
| --- | --- |
| [AbstractPropertyStoreJunitTest.java](AbstractPropertyStoreJunitTest.java) | JUnit test class with 39 local @Test methods. Declaration: `public abstract class AbstractPropertyStoreJunitTest`. Methods: `initPropertyStore`, `testEmptyStore`, `existKONull`, `existKOEmpty`, `existfalse`, `addPropertyOKsimple`, `addPropertyOKLogLevel`, `addPropertyOKDate`, `addPropertyKOAlreadyExist`, `addPropertyKONull`. 41 distinct public/protected method names in total. |
| [CardinalPoint.java](CardinalPoint.java) | Test fixture, example, or helper used by this module tests. Declaration: `public class CardinalPoint extends Property<Point>`. Methods: `fromString`, `north`, `south`, `east`, `west`. |
| [EstateLedgerErrorTest.java](EstateLedgerErrorTest.java) | JUnit test class with 9 local @Test methods. Declaration: `public class EstateLedgerErrorTest`. Methods: `testgetExistKO`, `testgetReadAll`, `testCreateKO`, `testReadKO`, `testUpdateKO`, `testUpdateKO2`, `tesDeleteKO`, `testListProperties`, `testClearKO`. |
| [EstateLedgerPrefixTest.java](EstateLedgerPrefixTest.java) | Test subclass or test support; inherited coverage may come from its superclass. Declaration: `public class EstateLedgerPrefixTest extends AbstractPropertyStoreJunitTest`. Methods: `initPropertyStore`, `tearDown`. 3 distinct public/protected method names in total. |
| [EstateLedgerSchemaTest.java](EstateLedgerSchemaTest.java) | JUnit test class with 1 local @Test method. Declaration: `public class EstateLedgerSchemaTest`. Methods: `initStore`, `tearDown`, `testCreateSchema`. 4 distinct public/protected method names in total. |
| [EstateLedgerTest.java](EstateLedgerTest.java) | JUnit test class with 2 local @Test methods. Declaration: `public class EstateLedgerTest extends AbstractPropertyStoreJunitTest`. Methods: `initPropertyStore`, `tearDown`, `initEstateLedger`, `testClear`. 5 distinct public/protected method names in total. |
| [InMemoryPropertiesStoreTest.java](InMemoryPropertiesStoreTest.java) | JUnit test class with 15 local @Test methods. Declaration: `public class InMemoryPropertiesStoreTest extends AbstractPropertyStoreJunitTest`. Methods: `initPropertyStore`, `exist_filled`, `valueFixed`, `testProperty`, `testInheritMethods`, `testInitStores`, `testWithInvalidFileFailed`, `testWithInvalidFileFailed2`, `testInvalidXML`, `testListProperties`. 17 distinct public/protected method names in total. |
| [MultiValuedPropertyTest.java](MultiValuedPropertyTest.java) | JUnit test class with 6 local @Test methods. Declaration: `public class MultiValuedPropertyTest`. Methods: `put`, `putAll`, `values`, `entrySet`, `fromString`, `testMultiSet`, `testMultiList`, `testMultiMap`, `testMultiMapError`, `testMultiMap2`. 11 distinct public/protected method names in total. Empty or null-only bodies include `values`, `entrySet`; inspect whether they are intentional no-ops or unfinished operations. |
| [PropertyFactoryTest.java](PropertyFactoryTest.java) | JUnit test class with 11 local @Test methods. Declaration: `public class PropertyFactoryTest`. Methods: `testPropertyFactory`, `testPropertyFactory1`, `testPropertyFactory3`, `testPropertyFactory4`, `testPropertyFactory5`, `testPropertyFactory6`, `testPropertyFactory7`, `testPropertyFactory8`, `testPropertyFactory9`, `testCreateProperty`. 11 distinct public/protected method names in total. |
| [PropertyTest.java](PropertyTest.java) | JUnit test class with 31 local @Test methods. Declaration: `public class PropertyTest`. Methods: `tesInitEstateScroll`, `tesInitPropertyDouble`, `testInitPropertyDoubleInvalid`, `testInitPropertyBigDecimalInvalid`, `testInitPropertyBigIntegerInvalid`, `testInitPropertyBooleanInvalid`, `testInitPropertyFloatInvalid`, `testInitPropertyIntInvalid`, `testInitPropertyLongInvalid`, `testInitPropertyShortInvalid`. 31 distinct public/protected method names in total. |

## Change guidance

- Reuse the module test setup and shared contract superclasses; inspect inherited tests as well as local @Test methods.
- Keep referenced XML, SQL, properties, or backend fixtures aligned with test initialization. Integration naming and lifecycle are described in the module/project guides.

## Related project types imported here

| Type | Local consumers |
| --- | --- |
| [DragonRider](../../../../../../main/java/org/dragonrider/DragonRider.java) | `InMemoryPropertiesStoreTest` |
| [RelicVault](../../../../../../main/java/org/dragonrider/core/RelicVault.java) | `AbstractPropertyStoreJunitTest` |
| [InvalidPropertyTypeException](../../../../../../main/java/org/dragonrider/exception/InvalidPropertyTypeException.java) | `PropertyTest` |
| [PropertyAccessException](../../../../../../main/java/org/dragonrider/exception/PropertyAccessException.java) | `EstateLedgerErrorTest` |
| [PropertyAlreadyExistException](../../../../../../main/java/org/dragonrider/exception/PropertyAlreadyExistException.java) | `AbstractPropertyStoreJunitTest` |
| [PropertyNotFoundException](../../../../../../main/java/org/dragonrider/exception/PropertyNotFoundException.java) | `AbstractPropertyStoreJunitTest` |
| [EstateScroll](../../../../../../main/java/org/dragonrider/property/EstateScroll.java) | `AbstractPropertyStoreJunitTest`, `EstateLedgerErrorTest`, `InMemoryPropertiesStoreTest`, `PropertyFactoryTest`, `PropertyTest` |
| [Property](../../../../../../main/java/org/dragonrider/property/Property.java) | `AbstractPropertyStoreJunitTest`, `CardinalPoint`, `InMemoryPropertiesStoreTest`, `PropertyFactoryTest` |
| [PropertyBigDecimal](../../../../../../main/java/org/dragonrider/property/PropertyBigDecimal.java) | `PropertyTest` |
| [PropertyBigInteger](../../../../../../main/java/org/dragonrider/property/PropertyBigInteger.java) | `PropertyTest` |
| [PropertyBoolean](../../../../../../main/java/org/dragonrider/property/PropertyBoolean.java) | `PropertyTest` |
| [PropertyByte](../../../../../../main/java/org/dragonrider/property/PropertyByte.java) | `PropertyTest` |
| [PropertyCalendar](../../../../../../main/java/org/dragonrider/property/PropertyCalendar.java) | `PropertyTest` |
| [PropertyClass](../../../../../../main/java/org/dragonrider/property/PropertyClass.java) | `PropertyTest` |
| [PropertyDate](../../../../../../main/java/org/dragonrider/property/PropertyDate.java) | `AbstractPropertyStoreJunitTest`, `InMemoryPropertiesStoreTest`, `PropertyTest` |
| [PropertyDouble](../../../../../../main/java/org/dragonrider/property/PropertyDouble.java) | `PropertyTest` |
| [PropertyFloat](../../../../../../main/java/org/dragonrider/property/PropertyFloat.java) | `PropertyTest` |
| [PropertyInt](../../../../../../main/java/org/dragonrider/property/PropertyInt.java) | `PropertyTest` |

Additional local dependencies are visible in the Java import lists.
