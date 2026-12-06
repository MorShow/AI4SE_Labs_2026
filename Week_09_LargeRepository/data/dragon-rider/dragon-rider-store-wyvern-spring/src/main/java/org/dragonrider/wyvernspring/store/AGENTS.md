<!-- Hierarchical repository guide. Keep paths and responsibilities aligned with the source. -->
# Agent guide: dragon-rider/dragon-rider-store-wyvern-spring/src/main/java/org/dragonrider/wyvernspring/store

Persistence adapter implementations for this module. Elasticsearch/Jest connection and query support, Gson converters, and feature/property/event stores.

Parent context: [../AGENTS.md](../AGENTS.md). Owning module: [dragon-rider-store-wyvern-spring](../../../../../../../AGENTS.md). Project overview: [architecture/build guide](../../../../../../../../AGENTS.md).

This is a leaf directory; there are no child directories in the inspected snapshot.

## Direct files

| File | Responsibility and useful details |
| --- | --- |
| [EventRepositoryWyvernSpring.java](EventRepositoryWyvernSpring.java) | Audit event persistence adapter/support. Declaration: `public class EventRepositoryWyvernSpring extends AbstractEventRepository`. Methods: `saveEvent`, `searchFeatureUsageEvents`, `purgeFeatureUsage`, `purgeAuditTrail`, `createSchema`. 15 distinct public/protected method names in total. |
| [PropertyStoreWyvernSpring.java](PropertyStoreWyvernSpring.java) | Property persistence adapter. Declaration: `public class PropertyStoreWyvernSpring extends AbstractPropertyStore`. Methods: `existProperty`, `createProperty`, `readProperty`, `deleteProperty`, `readAllProperties`, `listPropertyNames`, `clear`, `createSchema`. 11 distinct public/protected method names in total. |
| [RelicVaultWyvernSpring.java](RelicVaultWyvernSpring.java) | Feature persistence adapter/support. Declaration: `public class RelicVaultWyvernSpring extends AbstractRelicVault`. Methods: `enable`, `disable`, `exist`, `create`, `read`, `readAll`, `delete`, `update`, `grantRoleOnFeature`, `removeRoleFromFeature`. 22 distinct public/protected method names in total. |

## Change guidance

- Preserve the core persistence contract and representation shape for feature permissions, groups, strategies, and custom properties.
- Use existing adapter contract suites from dragon-rider-test. Inspect stub/null-return paths before relying on an operation.

## Related project types imported here

| Type | Local consumers |
| --- | --- |
| [Event](../../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/audit/Event.java) | `EventRepositoryWyvernSpring` |
| [EventConstants](../../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/audit/EventConstants.java) | `EventRepositoryWyvernSpring` |
| [EventQueryDefinition](../../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/audit/EventQueryDefinition.java) | `EventRepositoryWyvernSpring` |
| [EventSeries](../../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/audit/EventSeries.java) | `EventRepositoryWyvernSpring` |
| [MutableHitCount](../../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/audit/MutableHitCount.java) | `EventRepositoryWyvernSpring` |
| [TimeSeriesChart](../../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/audit/chart/TimeSeriesChart.java) | `EventRepositoryWyvernSpring` |
| [AbstractEventRepository](../../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/audit/repository/AbstractEventRepository.java) | `EventRepositoryWyvernSpring` |
| [Feature](../../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/core/Feature.java) | `RelicVaultWyvernSpring` |
| [RelicVault](../../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/core/RelicVault.java) | `RelicVaultWyvernSpring` |
| [Property](../../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/property/Property.java) | `PropertyStoreWyvernSpring` |
| [AbstractPropertyStore](../../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/property/store/AbstractPropertyStore.java) | `PropertyStoreWyvernSpring` |
| [AbstractRelicVault](../../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/store/AbstractRelicVault.java) | `RelicVaultWyvernSpring` |
| [Util](../../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/utils/Util.java) | `EventRepositoryWyvernSpring`, `PropertyStoreWyvernSpring`, `RelicVaultWyvernSpring` |
| [WyvernSpringConnection](../WyvernSpringConnection.java) | `EventRepositoryWyvernSpring`, `PropertyStoreWyvernSpring`, `RelicVaultWyvernSpring` |
| [WyvernSpringQueryBuilder](../WyvernSpringQueryBuilder.java) | `EventRepositoryWyvernSpring`, `PropertyStoreWyvernSpring`, `RelicVaultWyvernSpring` |

## Related test entry points

- [dragon-rider/dragon-rider-store-wyvern-spring/src/test/java/org/dragonrider/wyvernspring/store/EventRepositoryWyvernSpringTest.java](../../../../../../test/java/org/dragonrider/wyvernspring/store/EventRepositoryWyvernSpringTest.java).
- [dragon-rider/dragon-rider-store-wyvern-spring/src/test/java/org/dragonrider/wyvernspring/store/PropertyStoreWyvernSpringTest.java](../../../../../../test/java/org/dragonrider/wyvernspring/store/PropertyStoreWyvernSpringTest.java).
- [dragon-rider/dragon-rider-store-wyvern-spring/src/test/java/org/dragonrider/wyvernspring/store/RelicVaultWyvernSpringTest.java](../../../../../../test/java/org/dragonrider/wyvernspring/store/RelicVaultWyvernSpringTest.java).
