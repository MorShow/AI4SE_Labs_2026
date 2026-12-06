<!-- Hierarchical repository guide. Keep paths and responsibilities aligned with the source. -->
# Agent guide: dragon-rider/dragon-rider-core/src/main/java/org/dragonrider/store/kv

Reusable key/value driver and feature/property/event adapters. The event adapter has placeholder query/aggregation methods.

Parent context: [../AGENTS.md](../AGENTS.md). Owning module: [dragon-rider-core](../../../../../../../AGENTS.md). Project overview: [architecture/build guide](../../../../../../../../AGENTS.md).

This is a leaf directory; there are no child directories in the inspected snapshot.

## Direct files

| File | Responsibility and useful details |
| --- | --- |
| [KeyValueDriver.java](KeyValueDriver.java) | Storage-driver abstraction and key conventions for reusable key/value adapters. |
| [KeyValueEventRepository.java](KeyValueEventRepository.java) | Key/value audit event writer; many query/aggregation methods return null and purge methods are empty. Methods: `createSchema`, `saveEvent`, `searchFeatureUsageEvents`, `purgeFeatureUsage`, `purgeAuditTrail`. 14 distinct public/protected method names in total. Empty or null-only bodies include `createSchema`, `getEventByUUID`, `getFeatureUsageHitCount`, `getFeatureUsageHistory`, `searchFeatureUsageEvents`, `purgeFeatureUsage`; inspect whether they are intentional no-ops or unfinished operations. |
| [KeyValuePropertyStore.java](KeyValuePropertyStore.java) | Reusable property-store implementation over a KeyValueDriver and PropertyMapper. Methods: `existProperty`, `createProperty`, `readProperty`, `deleteProperty`, `readAllProperties`, `listPropertyNames`, `clear`. 11 distinct public/protected method names in total. |
| [KeyValueRelicVault.java](KeyValueRelicVault.java) | Reusable abstract feature-store implementation over a KeyValueDriver and FeatureMapper. Methods: `exist`, `update`, `read`, `readAll`, `create`, `delete`, `clear`. 11 distinct public/protected method names in total. |

## Change guidance

- Preserve the core persistence contract and representation shape for feature permissions, groups, strategies, and custom properties.
- Use existing adapter contract suites from dragon-rider-test. Inspect stub/null-return paths before relying on an operation.

## Related project types imported here

| Type | Local consumers |
| --- | --- |
| [Event](../../audit/Event.java) | `KeyValueDriver`, `KeyValueEventRepository` |
| [EventConstants](../../audit/EventConstants.java) | `KeyValueEventRepository` |
| [EventQueryDefinition](../../audit/EventQueryDefinition.java) | `KeyValueEventRepository` |
| [EventSeries](../../audit/EventSeries.java) | `KeyValueEventRepository` |
| [MutableHitCount](../../audit/MutableHitCount.java) | `KeyValueEventRepository` |
| [TimeSeriesChart](../../audit/chart/TimeSeriesChart.java) | `KeyValueEventRepository` |
| [AbstractEventRepository](../../audit/repository/AbstractEventRepository.java) | `KeyValueEventRepository` |
| [Feature](../../core/Feature.java) | `KeyValueRelicVault` |
| [FeatureAlreadyExistException](../../exception/FeatureAlreadyExistException.java) | `KeyValueRelicVault` |
| [FeatureNotFoundException](../../exception/FeatureNotFoundException.java) | `KeyValueRelicVault` |
| [PropertyAlreadyExistException](../../exception/PropertyAlreadyExistException.java) | `KeyValuePropertyStore` |
| [PropertyNotFoundException](../../exception/PropertyNotFoundException.java) | `KeyValuePropertyStore` |
| [EventMapper](../../mapper/EventMapper.java) | `KeyValueEventRepository` |
| [FeatureMapper](../../mapper/FeatureMapper.java) | `KeyValueRelicVault` |
| [PropertyMapper](../../mapper/PropertyMapper.java) | `KeyValuePropertyStore` |
| [Property](../../property/Property.java) | `KeyValuePropertyStore` |
| [AbstractPropertyStore](../../property/store/AbstractPropertyStore.java) | `KeyValuePropertyStore` |
| [AbstractRelicVault](../AbstractRelicVault.java) | `KeyValueRelicVault` |

Additional local dependencies are visible in the Java import lists.
