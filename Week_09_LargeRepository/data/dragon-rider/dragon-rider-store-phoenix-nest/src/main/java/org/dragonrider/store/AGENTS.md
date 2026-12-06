<!-- Hierarchical repository guide. Keep paths and responsibilities aligned with the source. -->
# Agent guide: dragon-rider/dragon-rider-store-phoenix-nest/src/main/java/org/dragonrider/store

Persistence adapter implementations for this module. Redis/Jedis feature/property/audit storage and cache manager, with connection pooling and Sentinel support.

Parent context: [../AGENTS.md](../AGENTS.md). Owning module: [dragon-rider-store-phoenix-nest](../../../../../../AGENTS.md). Project overview: [architecture/build guide](../../../../../../../AGENTS.md).

This is a leaf directory; there are no child directories in the inspected snapshot.

## Direct files

| File | Responsibility and useful details |
| --- | --- |
| [EventRepositoryPhoenixNest.java](EventRepositoryPhoenixNest.java) | Audit event persistence adapter/support. Declaration: `public class EventRepositoryPhoenixNest extends AbstractEventRepository`. Methods: `createSchema`, `saveEvent`, `searchFeatureUsageEvents`, `purgeAuditTrail`, `purgeFeatureUsage`. 13 distinct public/protected method names in total. Source includes TODO/FIXME notes. Empty or null-only bodies include `createSchema`, `purgeAuditTrail`, `purgeFeatureUsage`; inspect whether they are intentional no-ops or unfinished operations. |
| [package-info.java](package-info.java) | Package declaration/documentation; no executable class is declared. |
| [PropertyStorePhoenixNest.java](PropertyStorePhoenixNest.java) | Property persistence adapter. Declaration: `public class PropertyStorePhoenixNest extends AbstractPropertyStore`. Methods: `existProperty`, `createProperty`, `readProperty`, `deleteProperty`, `readAllProperties`, `listPropertyNames`, `clear`. 10 distinct public/protected method names in total. |
| [RelicVaultPhoenixNest.java](RelicVaultPhoenixNest.java) | Feature persistence adapter/support. Declaration: `public class RelicVaultPhoenixNest extends AbstractRelicVault`. Methods: `exist`, `read`, `update`, `enable`, `disable`, `create`, `readAll`, `delete`, `grantRoleOnFeature`, `removeRoleFromFeature`. 21 distinct public/protected method names in total. |

## Change guidance

- Preserve the core persistence contract and representation shape for feature permissions, groups, strategies, and custom properties.
- Use existing adapter contract suites from dragon-rider-test. Inspect stub/null-return paths before relying on an operation.

## Related project types imported here

| Type | Local consumers |
| --- | --- |
| [Event](../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/audit/Event.java) | `EventRepositoryPhoenixNest` |
| [EventConstants](../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/audit/EventConstants.java) | `EventRepositoryPhoenixNest` |
| [EventQueryDefinition](../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/audit/EventQueryDefinition.java) | `EventRepositoryPhoenixNest` |
| [EventSeries](../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/audit/EventSeries.java) | `EventRepositoryPhoenixNest` |
| [MutableHitCount](../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/audit/MutableHitCount.java) | `EventRepositoryPhoenixNest` |
| [TimeSeriesChart](../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/audit/chart/TimeSeriesChart.java) | `EventRepositoryPhoenixNest` |
| [AbstractEventRepository](../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/audit/repository/AbstractEventRepository.java) | `EventRepositoryPhoenixNest` |
| [Feature](../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/core/Feature.java) | `RelicVaultPhoenixNest` |
| [RelicVault](../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/core/RelicVault.java) | `RelicVaultPhoenixNest` |
| [FeatureAlreadyExistException](../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/exception/FeatureAlreadyExistException.java) | `RelicVaultPhoenixNest` |
| [FeatureNotFoundException](../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/exception/FeatureNotFoundException.java) | `RelicVaultPhoenixNest` |
| [GroupNotFoundException](../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/exception/GroupNotFoundException.java) | `RelicVaultPhoenixNest` |
| [PropertyAlreadyExistException](../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/exception/PropertyAlreadyExistException.java) | `PropertyStorePhoenixNest` |
| [Property](../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/property/Property.java) | `PropertyStorePhoenixNest` |
| [AbstractPropertyStore](../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/property/store/AbstractPropertyStore.java) | `PropertyStorePhoenixNest` |
| [Util](../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/utils/Util.java) | `EventRepositoryPhoenixNest`, `PropertyStorePhoenixNest`, `RelicVaultPhoenixNest` |
| [PhoenixNestConnection](../phoenixnest/PhoenixNestConnection.java) | `EventRepositoryPhoenixNest`, `PropertyStorePhoenixNest`, `RelicVaultPhoenixNest` |
| [PhoenixNestContants](../phoenixnest/PhoenixNestContants.java) | `EventRepositoryPhoenixNest` |

Additional local dependencies are visible in the Java import lists.

## Related test entry points

- [dragon-rider/dragon-rider-store-phoenix-nest/src/test/java/org/dragonrider/store/it/PropertyStorePhoenixNestTestIT.java](../../../../../test/java/org/dragonrider/store/it/PropertyStorePhoenixNestTestIT.java).
- [dragon-rider/dragon-rider-store-phoenix-nest/src/test/java/org/dragonrider/store/it/RelicVaultPhoenixNestTestIT.java](../../../../../test/java/org/dragonrider/store/it/RelicVaultPhoenixNestTestIT.java).
