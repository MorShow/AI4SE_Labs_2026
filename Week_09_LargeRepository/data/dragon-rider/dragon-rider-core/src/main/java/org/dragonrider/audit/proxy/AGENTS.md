<!-- Hierarchical repository guide. Keep paths and responsibilities aligned with the source. -->
# Agent guide: dragon-rider/dragon-rider-core/src/main/java/org/dragonrider/audit/proxy

Feature/property store decorators that publish audit events around delegated operations.

Parent context: [../AGENTS.md](../AGENTS.md). Owning module: [dragon-rider-core](../../../../../../../AGENTS.md). Project overview: [architecture/build guide](../../../../../../../../AGENTS.md).

This is a leaf directory; there are no child directories in the inspected snapshot.

## Direct files

| File | Responsibility and useful details |
| --- | --- |
| [package-info.java](package-info.java) | Package declaration/documentation; no executable class is declared. |
| [PropertyStoreAuditProxy.java](PropertyStoreAuditProxy.java) | Property-store decorator publishing audit events around delegated operations. Methods: `createProperty`, `updateProperty`, `deleteProperty`, `existProperty`, `readProperty`, `readAllProperties`, `listPropertyNames`, `clear`, `importProperties`, `createSchema`. 12 distinct public/protected method names in total. |
| [RelicVaultAuditProxy.java](RelicVaultAuditProxy.java) | Feature-store decorator publishing audit events around delegated operations. Methods: `createSchema`, `enable`, `disable`, `create`, `delete`, `update`, `grantRoleOnFeature`, `removeRoleFromFeature`, `enableGroup`, `disableGroup`. 21 distinct public/protected method names in total. |

## Change guidance

- Keep event action/type names, query time ranges, and repository aggregation semantics aligned. Preserve asynchronous publisher shutdown behavior when changing lifecycle code.

## Related project types imported here

| Type | Local consumers |
| --- | --- |
| [DragonRider](../../DragonRider.java) | `PropertyStoreAuditProxy`, `RelicVaultAuditProxy` |
| [EventBuilder](../EventBuilder.java) | `PropertyStoreAuditProxy`, `RelicVaultAuditProxy` |
| [EventPublisher](../EventPublisher.java) | `PropertyStoreAuditProxy`, `RelicVaultAuditProxy` |
| [Feature](../../core/Feature.java) | `RelicVaultAuditProxy` |
| [RelicVault](../../core/RelicVault.java) | `RelicVaultAuditProxy` |
| [Property](../../property/Property.java) | `PropertyStoreAuditProxy` |
| [PropertyStore](../../property/store/PropertyStore.java) | `PropertyStoreAuditProxy` |

## Related test entry points

- [dragon-rider/dragon-rider-core/src/test/java/org/dragonrider/test/audit/PropertyStoreAuditProxyTest.java](../../../../../../test/java/org/dragonrider/test/audit/PropertyStoreAuditProxyTest.java).
- [dragon-rider/dragon-rider-core/src/test/java/org/dragonrider/test/audit/RelicVaultAuditProxyTest.java](../../../../../../test/java/org/dragonrider/test/audit/RelicVaultAuditProxyTest.java).
