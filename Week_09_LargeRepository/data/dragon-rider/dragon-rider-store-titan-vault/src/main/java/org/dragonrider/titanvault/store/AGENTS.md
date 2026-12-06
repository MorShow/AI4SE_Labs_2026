<!-- Hierarchical repository guide. Keep paths and responsibilities aligned with the source. -->
# Agent guide: dragon-rider/dragon-rider-store-titan-vault/src/main/java/org/dragonrider/titanvault/store

Persistence adapter implementations for this module. Couchbase feature/property stores, connection and JSON document mapping; its event class is a view-query example rather than an EventRepository implementation.

Parent context: [../AGENTS.md](../AGENTS.md). Owning module: [dragon-rider-store-titan-vault](../../../../../../../AGENTS.md). Project overview: [architecture/build guide](../../../../../../../../AGENTS.md).

This is a leaf directory; there are no child directories in the inspected snapshot.

## Direct files

| File | Responsibility and useful details |
| --- | --- |
| [EventRepositoryTitanVault.java](EventRepositoryTitanVault.java) | Couchbase view-query example; not an implementation of the core EventRepository contract. Methods: `queryView`. |
| [PropertyStoreTitanVault.java](PropertyStoreTitanVault.java) | Property persistence adapter. Declaration: `public class PropertyStoreTitanVault extends AbstractPropertyStore`. Methods: `createSchema`, `existProperty`, `createProperty`, `readProperty`, `deleteProperty`, `readAllProperties`, `listPropertyNames`, `clear`. 10 distinct public/protected method names in total. |
| [RelicVaultTitanVault.java](RelicVaultTitanVault.java) | Feature persistence adapter/support. Declaration: `public class RelicVaultTitanVault extends AbstractRelicVault`. Methods: `createSchema`, `exist`, `enable`, `disable`, `create`, `delete`, `read`, `readAll`, `update`, `grantRoleOnFeature`. 21 distinct public/protected method names in total. |

## Change guidance

- Preserve the core persistence contract and representation shape for feature permissions, groups, strategies, and custom properties.
- Use existing adapter contract suites from dragon-rider-test. Inspect stub/null-return paths before relying on an operation.

## Related project types imported here

| Type | Local consumers |
| --- | --- |
| [Feature](../../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/core/Feature.java) | `RelicVaultTitanVault` |
| [Property](../../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/property/Property.java) | `PropertyStoreTitanVault` |
| [AbstractPropertyStore](../../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/property/store/AbstractPropertyStore.java) | `PropertyStoreTitanVault` |
| [AbstractRelicVault](../../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/store/AbstractRelicVault.java) | `RelicVaultTitanVault` |
| [Util](../../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/utils/Util.java) | `PropertyStoreTitanVault`, `RelicVaultTitanVault` |
| [TitanVaultConnection](../TitanVaultConnection.java) | `PropertyStoreTitanVault`, `RelicVaultTitanVault` |
| [FeatureTitanVaultMapper](../mapper/FeatureTitanVaultMapper.java) | `RelicVaultTitanVault` |
| [PropertyTitanVaultMapper](../mapper/PropertyTitanVaultMapper.java) | `PropertyStoreTitanVault` |
| [FeatureJsonParser](../../../../../../../../dragon-rider-utils-json/src/main/java/org/dragonrider/utils/json/FeatureJsonParser.java) | `RelicVaultTitanVault` |
| [PropertyJsonParser](../../../../../../../../dragon-rider-utils-json/src/main/java/org/dragonrider/utils/json/PropertyJsonParser.java) | `PropertyStoreTitanVault` |

## Related test entry points

- [dragon-rider/dragon-rider-store-titan-vault/src/test/java/org/dragonrider/titanvault/test/PropertyStoreTitanVaultTest.java](../../../../../../test/java/org/dragonrider/titanvault/test/PropertyStoreTitanVaultTest.java).
- [dragon-rider/dragon-rider-store-titan-vault/src/test/java/org/dragonrider/titanvault/test/RelicVaultTitanVaultTest.java](../../../../../../test/java/org/dragonrider/titanvault/test/RelicVaultTitanVaultTest.java).
