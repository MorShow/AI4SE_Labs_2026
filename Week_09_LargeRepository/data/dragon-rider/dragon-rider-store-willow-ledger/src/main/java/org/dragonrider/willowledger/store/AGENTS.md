<!-- Hierarchical repository guide. Keep paths and responsibilities aligned with the source. -->
# Agent guide: dragon-rider/dragon-rider-store-willow-ledger/src/main/java/org/dragonrider/willowledger/store

Spring JDBC feature/property/audit persistence through TreasuryLedger, CustodyLedger, and AuditLedger.

Parent context: [../AGENTS.md](../AGENTS.md). Owning module: [dragon-rider-store-willow-ledger](../../../../../../../AGENTS.md). Project overview: [architecture/build guide](../../../../../../../../AGENTS.md).

## Immediate subdirectories

| Child guide | Responsibility | Original files below |
| --- | --- | ---: |
| [dto/](dto/AGENTS.md) | Hit-count projection data used by audit aggregation queries. | 1 |
| [rowmapper/](rowmapper/AGENTS.md) | JdbcTemplate ResultSet conversion for features, roles, custom properties, audit events, and hit counts. | 6 |

## Direct files

| File | Responsibility and useful details |
| --- | --- |
| [AuditLedger.java](AuditLedger.java) | Spring JdbcTemplate implementation of the audit repository contract. Methods: `createSchema`, `saveEvent`, `searchFeatureUsageEvents`, `purgeAuditTrail`, `purgeFeatureUsage`. 16 distinct public/protected method names in total. |
| [CustodyLedger.java](CustodyLedger.java) | Spring JdbcTemplate implementation of the property-store contract. Methods: `existProperty`, `createProperty`, `readProperty`, `updateProperty`, `deleteProperty`, `readAllProperties`, `listPropertyNames`, `clear`, `createSchema`. 14 distinct public/protected method names in total. |
| [package-info.java](package-info.java) | Package declaration/documentation; no executable class is declared. |
| [TreasuryLedger.java](TreasuryLedger.java) | Spring JdbcTemplate implementation of the feature-store contract. Methods: `enable`, `disable`, `exist`, `read`, `create`, `delete`, `grantRoleOnFeature`, `removeRoleFromFeature`, `enableGroup`, `disableGroup`. 23 distinct public/protected method names in total. |

## Change guidance

- Preserve the core persistence contract and representation shape for feature permissions, groups, strategies, and custom properties.
- Use existing adapter contract suites from dragon-rider-test. Inspect stub/null-return paths before relying on an operation.

## Related project types imported here

| Type | Local consumers |
| --- | --- |
| [Event](../../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/audit/Event.java) | `AuditLedger` |
| [EventQueryDefinition](../../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/audit/EventQueryDefinition.java) | `AuditLedger` |
| [EventSeries](../../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/audit/EventSeries.java) | `AuditLedger` |
| [MutableHitCount](../../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/audit/MutableHitCount.java) | `AuditLedger` |
| [TimeSeriesChart](../../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/audit/chart/TimeSeriesChart.java) | `AuditLedger` |
| [AbstractEventRepository](../../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/audit/repository/AbstractEventRepository.java) | `AuditLedger` |
| [EventRepository](../../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/audit/repository/EventRepository.java) | `AuditLedger` |
| [Feature](../../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/core/Feature.java) | `TreasuryLedger` |
| [RelicVault](../../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/core/RelicVault.java) | `TreasuryLedger` |
| [FeatureAccessException](../../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/exception/FeatureAccessException.java) | `CustodyLedger` |
| [FeatureAlreadyExistException](../../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/exception/FeatureAlreadyExistException.java) | `TreasuryLedger` |
| [FeatureNotFoundException](../../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/exception/FeatureNotFoundException.java) | `TreasuryLedger` |
| [GroupNotFoundException](../../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/exception/GroupNotFoundException.java) | `TreasuryLedger` |
| [PropertyAlreadyExistException](../../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/exception/PropertyAlreadyExistException.java) | `CustodyLedger` |
| [PropertyNotFoundException](../../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/exception/PropertyNotFoundException.java) | `CustodyLedger` |
| [Property](../../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/property/Property.java) | `CustodyLedger`, `TreasuryLedger` |
| [AbstractPropertyStore](../../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/property/store/AbstractPropertyStore.java) | `CustodyLedger` |
| [PropertyStore](../../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/property/store/PropertyStore.java) | `CustodyLedger` |

Additional local dependencies are visible in the Java import lists.
