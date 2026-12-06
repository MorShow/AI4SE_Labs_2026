<!-- Hierarchical repository guide. Keep paths and responsibilities aligned with the source. -->
# Agent guide: dragon-rider/dragon-rider-store-titan-vault/src/main/java/org/dragonrider/titanvault

Backend connection, constants, mapping, or integration types. Couchbase feature/property stores, connection and JSON document mapping; its event class is a view-query example rather than an EventRepository implementation.

Parent context: [../AGENTS.md](../AGENTS.md). Owning module: [dragon-rider-store-titan-vault](../../../../../../AGENTS.md). Project overview: [architecture/build guide](../../../../../../../AGENTS.md).

## Immediate subdirectories

| Child guide | Responsibility | Original files below |
| --- | --- | ---: |
| [mapper/](mapper/AGENTS.md) | Backend-specific feature/property/event conversion and document/row mapping. Couchbase feature/property stores, connection and JSON document mapping; its event class is a view-query example rather than an EventRepository implementation. | 2 |
| [store/](store/AGENTS.md) | Persistence adapter implementations for this module. Couchbase feature/property stores, connection and JSON document mapping; its event class is a view-query example rather than an EventRepository implementation. | 3 |

## Direct files

| File | Responsibility and useful details |
| --- | --- |
| [TitanVaultConnection.java](TitanVaultConnection.java) | Backend connection/client configuration and lifecycle support. Methods: `nodes`, `featureBucketName`, `propertyBucketName`, `auditBucketName`, `featureBucketPassword`, `propertyBucketPassword`, `auditBucketPassword`, `auditView`, `titanvaultEnvironment`, `addNode`. 40 distinct public/protected method names in total. |
| [TitanVaultConstants.java](TitanVaultConstants.java) | Shared names, keys, schema fields, or configuration constants for this integration. |

## Change guidance

- Follow the existing module extension contracts and reuse its helpers/configuration. Related project types imported here are linked below.

## Related project types imported here

| Type | Local consumers |
| --- | --- |
| [Event](../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/audit/Event.java) | `TitanVaultConstants` |
| [Util](../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/utils/Util.java) | `TitanVaultConnection` |
