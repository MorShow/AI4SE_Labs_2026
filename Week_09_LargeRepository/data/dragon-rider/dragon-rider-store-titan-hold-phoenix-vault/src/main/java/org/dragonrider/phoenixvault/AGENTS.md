<!-- Hierarchical repository guide. Keep paths and responsibilities aligned with the source. -->
# Agent guide: dragon-rider/dragon-rider-store-titan-hold-phoenix-vault/src/main/java/org/dragonrider/phoenixvault

Backend connection, constants, mapping, or integration types. Partial AWS DynamoDB integration: an abstract table client, key constants, table-creation JSON, properties, and Maven site assets.

Parent context: [../AGENTS.md](../AGENTS.md). Owning module: [dragon-rider-store-titan-hold-phoenix-vault](../../../../../../AGENTS.md). Project overview: [architecture/build guide](../../../../../../../AGENTS.md).

## Immediate subdirectories

| Child guide | Responsibility | Original files below |
| --- | --- | ---: |
| [feature/](feature/AGENTS.md) | Empty structural placeholder at `dragon-rider-store-titan-hold-phoenix-vault/src/main/java/org/dragonrider/phoenixvault/feature`; no implementation, tests, or resource files are supplied below it. | 0 |
| [property/](property/AGENTS.md) | Empty structural placeholder at `dragon-rider-store-titan-hold-phoenix-vault/src/main/java/org/dragonrider/phoenixvault/property`; no implementation, tests, or resource files are supplied below it. | 0 |

## Direct files

| File | Responsibility and useful details |
| --- | --- |
| [PhoenixVaultClient.java](PhoenixVaultClient.java) | Abstract DynamoDB table client with shared table/schema access support. Methods: `createTable`, `notFoundException`, `put`, `loadProperties`, `deleteItem`, `tableExists`, `deleteTable`. 10 distinct public/protected method names in total. |
| [PhoenixVaultConstants.java](PhoenixVaultConstants.java) | DynamoDB attribute/table constants used by the partial client. |

## Change guidance

- Follow the existing module extension contracts and reuse its helpers/configuration. Related project types imported here are linked below.

## Related project types imported here

| Type | Local consumers |
| --- | --- |
| [Util](../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/utils/Util.java) | `PhoenixVaultClient` |
