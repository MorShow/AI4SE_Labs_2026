<!-- Hierarchical repository guide. Keep paths and responsibilities aligned with the source. -->
# Agent guide: dragon-rider/dragon-rider-store-shaman-scroll-v3/src/main/java/org/dragonrider/mongo

Backend connection, constants, mapping, or integration types. MongoDB driver v3 document builders and mappers, feature/property/event stores, and Fongo-backed tests.

Parent context: [../AGENTS.md](../AGENTS.md). Owning module: [dragon-rider-store-shaman-scroll-v3](../../../../../../AGENTS.md). Project overview: [architecture/build guide](../../../../../../../AGENTS.md).

## Immediate subdirectories

| Child guide | Responsibility | Original files below |
| --- | --- | ---: |
| [mapper/](mapper/AGENTS.md) | Backend-specific feature/property/event conversion and document/row mapping. MongoDB driver v3 document builders and mappers, feature/property/event stores, and Fongo-backed tests. | 6 |
| [store/](store/AGENTS.md) | Persistence adapter implementations for this module. MongoDB driver v3 document builders and mappers, feature/property/event stores, and Fongo-backed tests. | 4 |

## Direct files

| File | Responsibility and useful details |
| --- | --- |
| [ShamanScrollConstants.java](ShamanScrollConstants.java) | Shared names, keys, schema fields, or configuration constants for this integration. |

## Change guidance

- Follow the existing module extension contracts and reuse its helpers/configuration. Related project types imported here are linked below.
