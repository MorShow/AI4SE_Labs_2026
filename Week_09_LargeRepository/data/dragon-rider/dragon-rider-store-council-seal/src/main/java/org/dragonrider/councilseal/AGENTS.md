<!-- Hierarchical repository guide. Keep paths and responsibilities aligned with the source. -->
# Agent guide: dragon-rider/dragon-rider-store-council-seal/src/main/java/org/dragonrider/councilseal

Backend connection, constants, mapping, or integration types. Consul key/value feature and property stores built on the core KeyValueDriver abstraction.

Parent context: [../AGENTS.md](../AGENTS.md). Owning module: [dragon-rider-store-council-seal](../../../../../../AGENTS.md). Project overview: [architecture/build guide](../../../../../../../AGENTS.md).

## Immediate subdirectories

| Child guide | Responsibility | Original files below |
| --- | --- | ---: |
| [store/](store/AGENTS.md) | Persistence adapter implementations for this module. Consul key/value feature and property stores built on the core KeyValueDriver abstraction. | 3 |

## Direct files

| File | Responsibility and useful details |
| --- | --- |
| [CouncilSealConnection.java](CouncilSealConnection.java) | Backend connection/client configuration and lifecycle support. Methods: `existKey`, `deleteKey`, `putValue`, `registerFeature`, `unregisterFeature`, `registerProperty`, `unregisterProperty`. 21 distinct public/protected method names in total. |
| [CouncilSealConstants.java](CouncilSealConstants.java) | Shared names, keys, schema fields, or configuration constants for this integration. |
| [package-info.java](package-info.java) | Package declaration/documentation; no executable class is declared. |

## Change guidance

- Follow the existing module extension contracts and reuse its helpers/configuration. Related project types imported here are linked below.

## Related project types imported here

| Type | Local consumers |
| --- | --- |
| [Event](../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/audit/Event.java) | `CouncilSealConnection` |
| [KeyValueDriver](../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/store/kv/KeyValueDriver.java) | `CouncilSealConnection` |
