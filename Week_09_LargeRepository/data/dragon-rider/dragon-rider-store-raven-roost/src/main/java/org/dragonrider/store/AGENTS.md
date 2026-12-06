<!-- Hierarchical repository guide. Keep paths and responsibilities aligned with the source. -->
# Agent guide: dragon-rider/dragon-rider-store-raven-roost/src/main/java/org/dragonrider/store

Persistence adapter implementations for this module. Ehcache dependency integration for caching and feature/property stores, plus an unfinished event adapter and Terracotta test configuration.

Parent context: [../AGENTS.md](../AGENTS.md). Owning module: [dragon-rider-store-raven-roost](../../../../../../AGENTS.md). Project overview: [architecture/build guide](../../../../../../../AGENTS.md).

This is a leaf directory; there are no child directories in the inspected snapshot.

## Direct files

| File | Responsibility and useful details |
| --- | --- |
| [EventRepositoryRavenRoost.java](EventRepositoryRavenRoost.java) | Audit event persistence adapter/support. Declaration: `public class EventRepositoryRavenRoost extends AbstractEventRepository`. Methods: `saveEvent`, `searchFeatureUsageEvents`, `purgeFeatureUsage`, `purgeAuditTrail`, `createSchema`. 12 distinct public/protected method names in total. Source includes TODO/FIXME notes. Empty or null-only bodies include `getEventByUUID`, `getFeatureUsageHitCount`, `getFeatureUsageHistory`, `searchFeatureUsageEvents`, `purgeFeatureUsage`, `getHostHitCount`; inspect whether they are intentional no-ops or unfinished operations. |
| [package-info.java](package-info.java) | Package declaration/documentation; no executable class is declared. |
| [PropertyStoreRavenRoost.java](PropertyStoreRavenRoost.java) | Property persistence adapter. Declaration: `public class PropertyStoreRavenRoost extends AbstractPropertyStore`. Methods: `existProperty`, `createProperty`, `readProperty`, `updateProperty`, `deleteProperty`, `readAllProperties`, `listPropertyNames`, `clear`. |
| [RelicVaultRavenRoost.java](RelicVaultRavenRoost.java) | Feature persistence adapter/support. Declaration: `public class RelicVaultRavenRoost extends AbstractRelicVault`. Methods: `exist`, `read`, `update`, `enable`, `disable`, `create`, `readAll`, `delete`, `grantRoleOnFeature`, `removeRoleFromFeature`. 18 distinct public/protected method names in total. |

## Change guidance

- Preserve the core persistence contract and representation shape for feature permissions, groups, strategies, and custom properties.
- Use existing adapter contract suites from dragon-rider-test. Inspect stub/null-return paths before relying on an operation.

## Related project types imported here

| Type | Local consumers |
| --- | --- |
| [Event](../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/audit/Event.java) | `EventRepositoryRavenRoost` |
| [EventQueryDefinition](../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/audit/EventQueryDefinition.java) | `EventRepositoryRavenRoost` |
| [EventSeries](../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/audit/EventSeries.java) | `EventRepositoryRavenRoost` |
| [MutableHitCount](../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/audit/MutableHitCount.java) | `EventRepositoryRavenRoost` |
| [TimeSeriesChart](../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/audit/chart/TimeSeriesChart.java) | `EventRepositoryRavenRoost` |
| [AbstractEventRepository](../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/audit/repository/AbstractEventRepository.java) | `EventRepositoryRavenRoost` |
| [EventRepository](../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/audit/repository/EventRepository.java) | `EventRepositoryRavenRoost` |
| [Feature](../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/core/Feature.java) | `RelicVaultRavenRoost` |
| [RelicVault](../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/core/RelicVault.java) | `RelicVaultRavenRoost` |
| [FeatureAlreadyExistException](../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/exception/FeatureAlreadyExistException.java) | `RelicVaultRavenRoost` |
| [FeatureNotFoundException](../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/exception/FeatureNotFoundException.java) | `RelicVaultRavenRoost` |
| [GroupNotFoundException](../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/exception/GroupNotFoundException.java) | `RelicVaultRavenRoost` |
| [PropertyAlreadyExistException](../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/exception/PropertyAlreadyExistException.java) | `PropertyStoreRavenRoost` |
| [PropertyNotFoundException](../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/exception/PropertyNotFoundException.java) | `PropertyStoreRavenRoost` |
| [Property](../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/property/Property.java) | `PropertyStoreRavenRoost` |
| [AbstractPropertyStore](../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/property/store/AbstractPropertyStore.java) | `PropertyStoreRavenRoost` |
| [Util](../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/utils/Util.java) | `PropertyStoreRavenRoost`, `RelicVaultRavenRoost` |
| [DragonRiderRavenRoostWrapper](../ravenroost/DragonRiderRavenRoostWrapper.java) | `PropertyStoreRavenRoost`, `RelicVaultRavenRoost` |

## Related test entry points

- [dragon-rider/dragon-rider-store-raven-roost/src/test/java/org/dragonrider/store/PropertyStoreRavenRoostTest.java](../../../../../test/java/org/dragonrider/store/PropertyStoreRavenRoostTest.java).
- [dragon-rider/dragon-rider-store-raven-roost/src/test/java/org/dragonrider/store/RelicVaultRavenRoostTest.java](../../../../../test/java/org/dragonrider/store/RelicVaultRavenRoostTest.java).
