<!-- Hierarchical repository guide. Keep paths and responsibilities aligned with the source. -->
# Agent guide: dragon-rider/dragon-rider-store-goblin-vault/src/main/java/org/dragonrider/goblinvault/store

Persistence adapter implementations for this module. HBase connection and schema support, row mappers, and feature/property/audit storage adapters.

Parent context: [../AGENTS.md](../AGENTS.md). Owning module: [dragon-rider-store-goblin-vault](../../../../../../../AGENTS.md). Project overview: [architecture/build guide](../../../../../../../../AGENTS.md).

This is a leaf directory; there are no child directories in the inspected snapshot.

## Direct files

| File | Responsibility and useful details |
| --- | --- |
| [EventRepositoryGoblinVault.java](EventRepositoryGoblinVault.java) | Audit event persistence adapter/support. Declaration: `public class EventRepositoryGoblinVault extends AbstractEventRepository`. Methods: `createSchema`, `saveEvent`, `searchFeatureUsageEvents`, `purgeFeatureUsage`, `purgeAuditTrail`. 14 distinct public/protected method names in total. |
| [PropertyStoreGoblinVault.java](PropertyStoreGoblinVault.java) | Property persistence adapter. Declaration: `public class PropertyStoreGoblinVault extends AbstractPropertyStore`. Methods: `createSchema`, `existProperty`, `createProperty`, `readProperty`, `deleteProperty`, `readAllProperties`, `listPropertyNames`, `clear`. |
| [RelicVaultGoblinVault.java](RelicVaultGoblinVault.java) | Feature persistence adapter/support. Declaration: `public class RelicVaultGoblinVault extends AbstractRelicVault`. Methods: `createSchema`, `exist`, `create`, `enable`, `disable`, `read`, `readAll`, `delete`, `update`, `clear`. 12 distinct public/protected method names in total. |

## Change guidance

- Preserve the core persistence contract and representation shape for feature permissions, groups, strategies, and custom properties.
- Use existing adapter contract suites from dragon-rider-test. Inspect stub/null-return paths before relying on an operation.

## Related project types imported here

| Type | Local consumers |
| --- | --- |
| [Event](../../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/audit/Event.java) | `EventRepositoryGoblinVault` |
| [EventConstants](../../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/audit/EventConstants.java) | `EventRepositoryGoblinVault` |
| [EventQueryDefinition](../../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/audit/EventQueryDefinition.java) | `EventRepositoryGoblinVault` |
| [EventSeries](../../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/audit/EventSeries.java) | `EventRepositoryGoblinVault` |
| [MutableHitCount](../../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/audit/MutableHitCount.java) | `EventRepositoryGoblinVault` |
| [TimeSeriesChart](../../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/audit/chart/TimeSeriesChart.java) | `EventRepositoryGoblinVault` |
| [AbstractEventRepository](../../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/audit/repository/AbstractEventRepository.java) | `EventRepositoryGoblinVault` |
| [Feature](../../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/core/Feature.java) | `RelicVaultGoblinVault` |
| [RelicVault](../../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/core/RelicVault.java) | `RelicVaultGoblinVault` |
| [AuditAccessException](../../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/exception/AuditAccessException.java) | `EventRepositoryGoblinVault` |
| [FeatureAccessException](../../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/exception/FeatureAccessException.java) | `RelicVaultGoblinVault` |
| [PropertyAccessException](../../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/exception/PropertyAccessException.java) | `PropertyStoreGoblinVault` |
| [Property](../../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/property/Property.java) | `PropertyStoreGoblinVault` |
| [AbstractPropertyStore](../../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/property/store/AbstractPropertyStore.java) | `PropertyStoreGoblinVault` |
| [PropertyStore](../../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/property/store/PropertyStore.java) | `PropertyStoreGoblinVault` |
| [AbstractRelicVault](../../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/store/AbstractRelicVault.java) | `RelicVaultGoblinVault` |
| [Util](../../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/utils/Util.java) | `EventRepositoryGoblinVault`, `PropertyStoreGoblinVault`, `RelicVaultGoblinVault` |
| [GoblinVaultConnection](../GoblinVaultConnection.java) | `EventRepositoryGoblinVault`, `PropertyStoreGoblinVault`, `RelicVaultGoblinVault` |

Additional local dependencies are visible in the Java import lists.

## Related test entry points

- [dragon-rider/dragon-rider-store-goblin-vault/src/test/java/org/dragonrider/goblinvault/EventRepositoryGoblinVaultTest.java](../../../../../../test/java/org/dragonrider/goblinvault/EventRepositoryGoblinVaultTest.java).
- [dragon-rider/dragon-rider-store-goblin-vault/src/test/java/org/dragonrider/goblinvault/PropertyStoreGoblinVaultTest.java](../../../../../../test/java/org/dragonrider/goblinvault/PropertyStoreGoblinVaultTest.java).
- [dragon-rider/dragon-rider-store-goblin-vault/src/test/java/org/dragonrider/goblinvault/RelicVaultGoblinVaultTest.java](../../../../../../test/java/org/dragonrider/goblinvault/RelicVaultGoblinVaultTest.java).
