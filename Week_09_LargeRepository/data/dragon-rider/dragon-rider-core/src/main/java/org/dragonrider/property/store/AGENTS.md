<!-- Hierarchical repository guide. Keep paths and responsibilities aligned with the source. -->
# Agent guide: dragon-rider/dragon-rider-core/src/main/java/org/dragonrider/property/store

PropertyStore CRUD contract and abstract, in-memory, and EstateLedger JDBC implementations with ResultSet mapping.

Parent context: [../AGENTS.md](../AGENTS.md). Owning module: [dragon-rider-core](../../../../../../../AGENTS.md). Project overview: [architecture/build guide](../../../../../../../../AGENTS.md).

This is a leaf directory; there are no child directories in the inspected snapshot.

## Direct files

| File | Responsibility and useful details |
| --- | --- |
| [AbstractPropertyStore.java](AbstractPropertyStore.java) | Property-store base providing shared XML imports, serialization, validation, and default operations. Methods: `importPropertiesFromXmlFile`, `toJson`, `assertPropertyExist`, `assertPropertyNotExist`, `assertPropertyNotNull`, `updateProperty`, `importProperties`, `readProperty`, `createSchema`. 10 distinct public/protected method names in total. |
| [EstateLedger.java](EstateLedger.java) | Core JDBC property store using DataSource and shared query generation. Methods: `createSchema`, `existProperty`, `createProperty`, `readProperty`, `updateProperty`, `deleteProperty`, `readAllProperties`, `listPropertyNames`, `clear`. 13 distinct public/protected method names in total. |
| [InMemoryPropertyStore.java](InMemoryPropertyStore.java) | In-memory property persistence with optional configuration-file initialization. Methods: `existProperty`, `createProperty`, `readProperty`, `deleteProperty`, `listPropertyNames`, `clear`, `readAllProperties`. 11 distinct public/protected method names in total. Empty or null-only bodies include `if`; inspect whether they are intentional no-ops or unfinished operations. |
| [JdbcPropertyMapper.java](JdbcPropertyMapper.java) | Storage/domain conversion. Declaration: `public class JdbcPropertyMapper`. Methods: `map`. |
| [package-info.java](package-info.java) | Package declaration/documentation; no executable class is declared. |
| [PropertyStore.java](PropertyStore.java) | Property persistence contract covering CRUD, enumeration, imports, and schema creation. |

## Change guidance

- Preserve the core persistence contract and representation shape for feature permissions, groups, strategies, and custom properties.
- Use existing adapter contract suites from dragon-rider-test. Inspect stub/null-return paths before relying on an operation.

## Related project types imported here

| Type | Local consumers |
| --- | --- |
| [XmlConfig](../../conf/XmlConfig.java) | `AbstractPropertyStore` |
| [XmlParser](../../conf/XmlParser.java) | `AbstractPropertyStore`, `InMemoryPropertyStore` |
| [PropertyAccessException](../../exception/PropertyAccessException.java) | `EstateLedger` |
| [PropertyAlreadyExistException](../../exception/PropertyAlreadyExistException.java) | `AbstractPropertyStore`, `EstateLedger` |
| [PropertyNotFoundException](../../exception/PropertyNotFoundException.java) | `AbstractPropertyStore`, `EstateLedger` |
| [EstateScroll](../EstateScroll.java) | `JdbcPropertyMapper` |
| [Property](../Property.java) | `AbstractPropertyStore`, `EstateLedger`, `InMemoryPropertyStore`, `JdbcPropertyMapper`, `PropertyStore` |
| [PropertyFactory](../util/PropertyFactory.java) | `JdbcPropertyMapper` |
| [JdbcQueryBuilder](../../store/JdbcQueryBuilder.java) | `EstateLedger` |
| [Util](../../utils/Util.java) | `AbstractPropertyStore`, `EstateLedger`, `InMemoryPropertyStore` |

## Related test entry points

- [dragon-rider/dragon-rider-core/src/test/java/org/dragonrider/lab/RelicVaultOverPropertyStore.java](../../../../../../test/java/org/dragonrider/lab/RelicVaultOverPropertyStore.java).
- [dragon-rider/dragon-rider-core/src/test/java/org/dragonrider/test/audit/PropertyStoreAuditProxyTest.java](../../../../../../test/java/org/dragonrider/test/audit/PropertyStoreAuditProxyTest.java).
- [dragon-rider/dragon-rider-core/src/test/java/org/dragonrider/test/property/AbstractPropertyStoreJunitTest.java](../../../../../../test/java/org/dragonrider/test/property/AbstractPropertyStoreJunitTest.java).
- [dragon-rider/dragon-rider-core/src/test/java/org/dragonrider/test/property/EstateLedgerErrorTest.java](../../../../../../test/java/org/dragonrider/test/property/EstateLedgerErrorTest.java).
- [dragon-rider/dragon-rider-core/src/test/java/org/dragonrider/test/property/EstateLedgerPrefixTest.java](../../../../../../test/java/org/dragonrider/test/property/EstateLedgerPrefixTest.java).
- [dragon-rider/dragon-rider-core/src/test/java/org/dragonrider/test/property/EstateLedgerSchemaTest.java](../../../../../../test/java/org/dragonrider/test/property/EstateLedgerSchemaTest.java).
- [dragon-rider/dragon-rider-core/src/test/java/org/dragonrider/test/property/EstateLedgerTest.java](../../../../../../test/java/org/dragonrider/test/property/EstateLedgerTest.java).
- [dragon-rider/dragon-rider-citadel-watch/src/test/java/org/dragonrider/citadelwatch/client/PropertyStoreCitadelWatchClientTest.java](../../../../../../../../dragon-rider-citadel-watch/src/test/java/org/dragonrider/citadelwatch/client/PropertyStoreCitadelWatchClientTest.java).

Further tests reference these types; search the source names and inspect inherited contract suites for complete coverage.
