<!-- Hierarchical repository guide. Keep paths and responsibilities aligned with the source. -->
# Agent guide: dragon-rider/dragon-rider-store-knot-weaver/src/main/java/org/dragonrider/knotweaver

Backend connection, constants, mapping, or integration types. Neo4j graph feature/property stores, graph labels and relationships, Cypher constants, and node mapping.

Parent context: [../AGENTS.md](../AGENTS.md). Owning module: [dragon-rider-store-knot-weaver](../../../../../../AGENTS.md). Project overview: [architecture/build guide](../../../../../../../AGENTS.md).

## Immediate subdirectories

| Child guide | Responsibility | Original files below |
| --- | --- | ---: |
| [mapper/](mapper/AGENTS.md) | Backend-specific feature/property/event conversion and document/row mapping. Neo4j graph feature/property stores, graph labels and relationships, Cypher constants, and node mapping. | 2 |
| [store/](store/AGENTS.md) | Persistence adapter implementations for this module. Neo4j graph feature/property stores, graph labels and relationships, Cypher constants, and node mapping. | 3 |

## Direct files

| File | Responsibility and useful details |
| --- | --- |
| [DragonRiderKnotWeaverConstants.java](DragonRiderKnotWeaverConstants.java) | Shared names, keys, schema fields, or configuration constants for this integration. |
| [DragonRiderKnotWeaverLabels.java](DragonRiderKnotWeaverLabels.java) | Neo4j graph labels for feature/property/group/strategy nodes. |
| [DragonRiderKnotWeaverRelationShips.java](DragonRiderKnotWeaverRelationShips.java) | Neo4j relationship types connecting features, properties, groups, and strategies. |
| [package-info.java](package-info.java) | Package declaration/documentation; no executable class is declared. |

## Change guidance

- Follow the existing module extension contracts and reuse its helpers/configuration. Related project types imported here are linked below.
