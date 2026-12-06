<!-- Hierarchical repository guide. Keep paths and responsibilities aligned with the source. -->
# Agent guide: dragon-rider/dragon-rider-store-dragon-hoard/src/main/java/org/dragonrider/dragonhoard/store

Persistence adapter implementations for this module. CouchDB-style document persistence using Ektorp/LightCouch dependencies, document models, views, and feature/property/event stores.

Parent context: [../AGENTS.md](../AGENTS.md). Owning module: [dragon-rider-store-dragon-hoard](../../../../../../../AGENTS.md). Project overview: [architecture/build guide](../../../../../../../../AGENTS.md).

This is a leaf directory; there are no child directories in the inspected snapshot.

## Direct files

| File | Responsibility and useful details |
| --- | --- |
| [EventStoreDragonHoard.java](EventStoreDragonHoard.java) | Audit event persistence adapter/support. Declaration: `public class EventStoreDragonHoard extends AbstractEventRepository`. Methods: `createSchema`, `saveEvent`, `searchFeatureUsageEvents`, `purgeFeatureUsage`, `purgeAuditTrail`, `createEvent`, `updateEvent`, `removeEvent`. 22 distinct public/protected method names in total. Empty or null-only bodies include `createSchema`, `purgeFeatureUsage`, `purgeAuditTrail`; inspect whether they are intentional no-ops or unfinished operations. |
| [PropertyStoreDragonHoard.java](PropertyStoreDragonHoard.java) | Property persistence adapter. Declaration: `public class PropertyStoreDragonHoard extends AbstractPropertyStore`. Methods: `createSchema`, `existProperty`, `createProperty`, `readProperty`, `deleteProperty`, `readAllProperties`, `listPropertyNames`, `clear`, `updateProperty`, `removeProperty`. 17 distinct public/protected method names in total. Empty or null-only bodies include `createSchema`; inspect whether they are intentional no-ops or unfinished operations. |
| [RelicVaultDragonHoard.java](RelicVaultDragonHoard.java) | Feature persistence adapter/support. Declaration: `public class RelicVaultDragonHoard extends AbstractRelicVault`. Methods: `enable`, `disable`, `exist`, `read`, `create`, `delete`, `grantRoleOnFeature`, `removeRoleFromFeature`, `readAll`, `update`. 27 distinct public/protected method names in total. Empty or null-only bodies include `createSchema`, `catch`; inspect whether they are intentional no-ops or unfinished operations. |

## Change guidance

- Preserve the core persistence contract and representation shape for feature permissions, groups, strategies, and custom properties.
- Use existing adapter contract suites from dragon-rider-test. Inspect stub/null-return paths before relying on an operation.

## Related project types imported here

| Type | Local consumers |
| --- | --- |
| [Event](../../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/audit/Event.java) | `EventStoreDragonHoard` |
| [EventQueryDefinition](../../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/audit/EventQueryDefinition.java) | `EventStoreDragonHoard` |
| [EventSeries](../../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/audit/EventSeries.java) | `EventStoreDragonHoard` |
| [MutableHitCount](../../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/audit/MutableHitCount.java) | `EventStoreDragonHoard` |
| [TimeSeriesChart](../../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/audit/chart/TimeSeriesChart.java) | `EventStoreDragonHoard` |
| [AbstractEventRepository](../../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/audit/repository/AbstractEventRepository.java) | `EventStoreDragonHoard` |
| [Feature](../../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/core/Feature.java) | `RelicVaultDragonHoard` |
| [FeatureAlreadyExistException](../../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/exception/FeatureAlreadyExistException.java) | `RelicVaultDragonHoard` |
| [FeatureNotFoundException](../../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/exception/FeatureNotFoundException.java) | `RelicVaultDragonHoard` |
| [GroupNotFoundException](../../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/exception/GroupNotFoundException.java) | `RelicVaultDragonHoard` |
| [PropertyAlreadyExistException](../../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/exception/PropertyAlreadyExistException.java) | `PropertyStoreDragonHoard` |
| [Property](../../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/property/Property.java) | `PropertyStoreDragonHoard` |
| [AbstractPropertyStore](../../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/property/store/AbstractPropertyStore.java) | `PropertyStoreDragonHoard` |
| [AbstractRelicVault](../../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/store/AbstractRelicVault.java) | `RelicVaultDragonHoard` |
| [Util](../../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/utils/Util.java) | `PropertyStoreDragonHoard`, `RelicVaultDragonHoard` |
| [DragonHoardConnection](../DragonHoardConnection.java) | `EventStoreDragonHoard`, `PropertyStoreDragonHoard`, `RelicVaultDragonHoard` |
| [DragonHoardEventView](../DragonHoardEventView.java) | `EventStoreDragonHoard` |
| [DragonHoardFeatureView](../DragonHoardFeatureView.java) | `RelicVaultDragonHoard` |

Additional local dependencies are visible in the Java import lists.

## Related test entry points

- [dragon-rider/dragon-rider-store-dragon-hoard/src/test/java/org/dragonrider/dragonhoard/store/EventStoreDragonHoardTest.java](../../../../../../test/java/org/dragonrider/dragonhoard/store/EventStoreDragonHoardTest.java).
- [dragon-rider/dragon-rider-store-dragon-hoard/src/test/java/org/dragonrider/dragonhoard/store/PropertyStoreDragonHoardTest.java](../../../../../../test/java/org/dragonrider/dragonhoard/store/PropertyStoreDragonHoardTest.java).
- [dragon-rider/dragon-rider-store-dragon-hoard/src/test/java/org/dragonrider/dragonhoard/store/RelicVaultDragonHoardTest.java](../../../../../../test/java/org/dragonrider/dragonhoard/store/RelicVaultDragonHoardTest.java).
