<!-- Hierarchical repository guide. Keep paths and responsibilities aligned with the source. -->
# Agent guide: dragon-rider/dragon-rider-core/src/main/java/org/dragonrider/store

Abstract/in-memory feature stores, RelicLedger JDBC persistence, JDBC query/schema constants, and feature/event row conversion.

Parent context: [../AGENTS.md](../AGENTS.md). Owning module: [dragon-rider-core](../../../../../../AGENTS.md). Project overview: [architecture/build guide](../../../../../../../AGENTS.md).

## Immediate subdirectories

| Child guide | Responsibility | Original files below |
| --- | --- | ---: |
| [kv/](kv/AGENTS.md) | Reusable key/value driver and feature/property/event adapters. The event adapter has placeholder query/aggregation methods. | 4 |

## Direct files

| File | Responsibility and useful details |
| --- | --- |
| [AbstractRelicVault.java](AbstractRelicVault.java) | Shared feature-store operations, including roles/groups, XML imports, and serialization. Methods: `importFeaturesFromXmlFile`, `enable`, `disable`, `grantRoleOnFeature`, `removeRoleFromFeature`, `readGroup`, `existGroup`, `enableGroup`, `disableGroup`, `addToGroup`. 20 distinct public/protected method names in total. |
| [InMemoryRelicVault.java](InMemoryRelicVault.java) | In-memory feature store implementing CRUD, role/group changes, imports, and XML initialization. Methods: `create`, `update`, `delete`, `grantRoleOnFeature`, `removeRoleFromFeature`, `exist`, `enable`, `disable`, `read`, `existGroup`. 21 distinct public/protected method names in total. |
| [JdbcEventMapper.java](JdbcEventMapper.java) | Storage/domain conversion. Declaration: `public class JdbcEventMapper`. Methods: `mapEvent`. |
| [JdbcFeatureMapper.java](JdbcFeatureMapper.java) | Storage/domain conversion. Declaration: `public class JdbcFeatureMapper`. Methods: `mapFeature`. |
| [JdbcQueryBuilder.java](JdbcQueryBuilder.java) | Builds SQL for feature, property, role, and audit operations, including configurable table/schema naming. Methods: `sqlCreateTableFeatures`, `sqlCreateTableRoles`, `sqlCreateTableCustomProperties`, `sqlCreateTableProperties`, `sqlCreateTableAudit`, `existFeature`, `existGroup`, `enableFeature`, `enableGroup`, `disableFeature`. 63 distinct public/protected method names in total. |
| [JdbcStoreConstants.java](JdbcStoreConstants.java) | Shared names, keys, schema fields, or configuration constants for this integration. |
| [package-info.java](package-info.java) | Package declaration/documentation; no executable class is declared. |
| [RelicLedger.java](RelicLedger.java) | Core JDBC feature store using DataSource and JdbcQueryBuilder. Methods: `createSchema`, `enable`, `disable`, `exist`, `read`, `create`, `delete`, `grantRoleOnFeature`, `removeRoleFromFeature`, `readAll`. 24 distinct public/protected method names in total. |

## Change guidance

- Preserve the core persistence contract and representation shape for feature permissions, groups, strategies, and custom properties.
- Use existing adapter contract suites from dragon-rider-test. Inspect stub/null-return paths before relying on an operation.

## Related project types imported here

| Type | Local consumers |
| --- | --- |
| [Event](../audit/Event.java) | `JdbcEventMapper` |
| [EventConstants](../audit/EventConstants.java) | `JdbcQueryBuilder`, `JdbcStoreConstants` |
| [EventQueryDefinition](../audit/EventQueryDefinition.java) | `JdbcQueryBuilder` |
| [XmlConfig](../conf/XmlConfig.java) | `AbstractRelicVault` |
| [XmlParser](../conf/XmlParser.java) | `AbstractRelicVault`, `InMemoryRelicVault` |
| [Feature](../core/Feature.java) | `AbstractRelicVault`, `InMemoryRelicVault`, `JdbcFeatureMapper`, `RelicLedger` |
| [RelicVault](../core/RelicVault.java) | `AbstractRelicVault`, `RelicLedger` |
| [FeatureAccessException](../exception/FeatureAccessException.java) | `RelicLedger` |
| [FeatureAlreadyExistException](../exception/FeatureAlreadyExistException.java) | `AbstractRelicVault`, `RelicLedger` |
| [FeatureNotFoundException](../exception/FeatureNotFoundException.java) | `AbstractRelicVault` |
| [GroupNotFoundException](../exception/GroupNotFoundException.java) | `AbstractRelicVault` |
| [Property](../property/Property.java) | `RelicLedger` |
| [JdbcPropertyMapper](../property/store/JdbcPropertyMapper.java) | `RelicLedger` |
| [JdbcUtils](../utils/JdbcUtils.java) | `RelicLedger` |
| [JsonUtils](../utils/JsonUtils.java) | `AbstractRelicVault` |
| [MappingUtil](../utils/MappingUtil.java) | `JdbcEventMapper`, `RelicLedger` |
| [Util](../utils/Util.java) | `AbstractRelicVault`, `RelicLedger` |

## Related test entry points

- [dragon-rider/dragon-rider-core/src/test/java/org/dragonrider/test/store/InMemoryRelicVaultTest.java](../../../../../test/java/org/dragonrider/test/store/InMemoryRelicVaultTest.java).
- [dragon-rider/dragon-rider-core/src/test/java/org/dragonrider/test/store/RelicLedgerCoreTest.java](../../../../../test/java/org/dragonrider/test/store/RelicLedgerCoreTest.java).
- [dragon-rider/dragon-rider-core/src/test/java/org/dragonrider/test/store/RelicLedgerErrorTest.java](../../../../../test/java/org/dragonrider/test/store/RelicLedgerErrorTest.java).
- [dragon-rider/dragon-rider-core/src/test/java/org/dragonrider/test/store/RelicLedgerPrefixTest.java](../../../../../test/java/org/dragonrider/test/store/RelicLedgerPrefixTest.java).
- [dragon-rider/dragon-rider-core/src/test/java/org/dragonrider/test/store/RelicLedgerSchemaTest.java](../../../../../test/java/org/dragonrider/test/store/RelicLedgerSchemaTest.java).
- [dragon-rider/dragon-rider-core/src/test/java/org/dragonrider/test/store/RelicLedgerTestInvalidData.java](../../../../../test/java/org/dragonrider/test/store/RelicLedgerTestInvalidData.java).
- [dragon-rider/dragon-rider-core/src/test/java/org/dragonrider/test/store/RelicLedgerXmlTest.java](../../../../../test/java/org/dragonrider/test/store/RelicLedgerXmlTest.java).
- [dragon-rider/dragon-rider-test/src/test/java/org/dragonrider/test/store/InMemoryRelicVaultTest.java](../../../../../../../dragon-rider-test/src/test/java/org/dragonrider/test/store/InMemoryRelicVaultTest.java).
