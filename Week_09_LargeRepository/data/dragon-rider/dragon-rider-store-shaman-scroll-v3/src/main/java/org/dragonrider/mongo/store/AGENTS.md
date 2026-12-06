<!-- Hierarchical repository guide. Keep paths and responsibilities aligned with the source. -->
# Agent guide: dragon-rider/dragon-rider-store-shaman-scroll-v3/src/main/java/org/dragonrider/mongo/store

Persistence adapter implementations for this module. MongoDB driver v3 document builders and mappers, feature/property/event stores, and Fongo-backed tests.

Parent context: [../AGENTS.md](../AGENTS.md). Owning module: [dragon-rider-store-shaman-scroll-v3](../../../../../../../AGENTS.md). Project overview: [architecture/build guide](../../../../../../../../AGENTS.md).

This is a leaf directory; there are no child directories in the inspected snapshot.

## Direct files

| File | Responsibility and useful details |
| --- | --- |
| [EventRepositoryMongo.java](EventRepositoryMongo.java) | Audit event persistence adapter/support. Declaration: `public class EventRepositoryMongo extends AbstractEventRepository`. Methods: `createSchema`, `saveEvent`, `searchFeatureUsageEvents`, `purgeFeatureUsage`, `purgeAuditTrail`. 13 distinct public/protected method names in total. Empty or null-only bodies include `purgeFeatureUsage`, `purgeAuditTrail`, `getEventByUUID`; inspect whether they are intentional no-ops or unfinished operations. |
| [package-info.java](package-info.java) | Package declaration/documentation; no executable class is declared. |
| [PropertyStoreMongo.java](PropertyStoreMongo.java) | Property persistence adapter. Declaration: `public class PropertyStoreMongo extends AbstractPropertyStore`. Methods: `existProperty`, `createProperty`, `readProperty`, `deleteProperty`, `clear`, `updateProperty`, `readAllProperties`, `listPropertyNames`, `createSchema`. 10 distinct public/protected method names in total. |
| [RelicVaultMongo.java](RelicVaultMongo.java) | Feature persistence adapter/support. Declaration: `public class RelicVaultMongo extends AbstractRelicVault`. Methods: `enable`, `disable`, `exist`, `read`, `create`, `delete`, `grantRoleOnFeature`, `removeRoleFromFeature`, `readAll`, `update`. 20 distinct public/protected method names in total. |

## Change guidance

- Preserve the core persistence contract and representation shape for feature permissions, groups, strategies, and custom properties.
- Use existing adapter contract suites from dragon-rider-test. Inspect stub/null-return paths before relying on an operation.

## Related project types imported here

| Type | Local consumers |
| --- | --- |
| [Event](../../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/audit/Event.java) | `EventRepositoryMongo` |
| [EventQueryDefinition](../../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/audit/EventQueryDefinition.java) | `EventRepositoryMongo` |
| [EventSeries](../../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/audit/EventSeries.java) | `EventRepositoryMongo` |
| [MutableHitCount](../../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/audit/MutableHitCount.java) | `EventRepositoryMongo` |
| [TimeSeriesChart](../../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/audit/chart/TimeSeriesChart.java) | `EventRepositoryMongo` |
| [AbstractEventRepository](../../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/audit/repository/AbstractEventRepository.java) | `EventRepositoryMongo` |
| [Feature](../../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/core/Feature.java) | `RelicVaultMongo` |
| [RelicVault](../../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/core/RelicVault.java) | `RelicVaultMongo` |
| [FeatureAlreadyExistException](../../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/exception/FeatureAlreadyExistException.java) | `RelicVaultMongo` |
| [FeatureNotFoundException](../../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/exception/FeatureNotFoundException.java) | `RelicVaultMongo` |
| [GroupNotFoundException](../../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/exception/GroupNotFoundException.java) | `RelicVaultMongo` |
| [PropertyAlreadyExistException](../../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/exception/PropertyAlreadyExistException.java) | `PropertyStoreMongo` |
| [Property](../../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/property/Property.java) | `PropertyStoreMongo` |
| [AbstractPropertyStore](../../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/property/store/AbstractPropertyStore.java) | `PropertyStoreMongo` |
| [AbstractRelicVault](../../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/store/AbstractRelicVault.java) | `RelicVaultMongo` |
| [Util](../../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/utils/Util.java) | `PropertyStoreMongo`, `RelicVaultMongo` |
| [ShamanScrollConstants](../ShamanScrollConstants.java) | `EventRepositoryMongo`, `PropertyStoreMongo`, `RelicVaultMongo` |
| [FeatureDocumentBuilder](../mapper/FeatureDocumentBuilder.java) | `RelicVaultMongo` |

Additional local dependencies are visible in the Java import lists.

## Related test entry points

- [dragon-rider/dragon-rider-store-shaman-scroll-v3/src/test/java/org/dragonrider/test/store/PropertyStoreMongoCollectionCore1Test.java](../../../../../../test/java/org/dragonrider/test/store/PropertyStoreMongoCollectionCore1Test.java).
- [dragon-rider/dragon-rider-store-shaman-scroll-v3/src/test/java/org/dragonrider/test/store/RelicVaultMongoCollectionCore1Test.java](../../../../../../test/java/org/dragonrider/test/store/RelicVaultMongoCollectionCore1Test.java).
