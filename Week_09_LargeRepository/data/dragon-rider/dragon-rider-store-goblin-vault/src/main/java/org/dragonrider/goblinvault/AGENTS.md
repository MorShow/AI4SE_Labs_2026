<!-- Hierarchical repository guide. Keep paths and responsibilities aligned with the source. -->
# Agent guide: dragon-rider/dragon-rider-store-goblin-vault/src/main/java/org/dragonrider/goblinvault

Backend connection, constants, mapping, or integration types. HBase connection and schema support, row mappers, and feature/property/audit storage adapters.

Parent context: [../AGENTS.md](../AGENTS.md). Owning module: [dragon-rider-store-goblin-vault](../../../../../../AGENTS.md). Project overview: [architecture/build guide](../../../../../../../AGENTS.md).

## Immediate subdirectories

| Child guide | Responsibility | Original files below |
| --- | --- | ---: |
| [mapper/](mapper/AGENTS.md) | Backend-specific feature/property/event conversion and document/row mapping. HBase connection and schema support, row mappers, and feature/property/audit storage adapters. | 3 |
| [store/](store/AGENTS.md) | Persistence adapter implementations for this module. HBase connection and schema support, row mappers, and feature/property/audit storage adapters. | 3 |

## Direct files

| File | Responsibility and useful details |
| --- | --- |
| [GoblinVaultConnection.java](GoblinVaultConnection.java) | Backend connection/client configuration and lifecycle support. Methods: `checkGoblinVaultConfiguration`, `createTable`, `truncateTable`, `listTablesName`. 5 distinct public/protected method names in total. Empty or null-only bodies include `catch`; inspect whether they are intentional no-ops or unfinished operations. |
| [GoblinVaultConstants.java](GoblinVaultConstants.java) | Shared names, keys, schema fields, or configuration constants for this integration. |

## Change guidance

- Follow the existing module extension contracts and reuse its helpers/configuration. Related project types imported here are linked below.

## Related project types imported here

| Type | Local consumers |
| --- | --- |
| [Util](../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/utils/Util.java) | `GoblinVaultConstants` |
