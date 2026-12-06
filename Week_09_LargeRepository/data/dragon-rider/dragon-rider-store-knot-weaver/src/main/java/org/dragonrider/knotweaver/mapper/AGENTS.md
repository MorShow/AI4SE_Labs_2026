<!-- Hierarchical repository guide. Keep paths and responsibilities aligned with the source. -->
# Agent guide: dragon-rider/dragon-rider-store-knot-weaver/src/main/java/org/dragonrider/knotweaver/mapper

Backend-specific feature/property/event conversion and document/row mapping. Neo4j graph feature/property stores, graph labels and relationships, Cypher constants, and node mapping.

Parent context: [../AGENTS.md](../AGENTS.md). Owning module: [dragon-rider-store-knot-weaver](../../../../../../../AGENTS.md). Project overview: [architecture/build guide](../../../../../../../../AGENTS.md).

This is a leaf directory; there are no child directories in the inspected snapshot.

## Direct files

| File | Responsibility and useful details |
| --- | --- |
| [KnotWeaverMapper.java](KnotWeaverMapper.java) | Storage/domain conversion. Declaration: `public class KnotWeaverMapper`. Methods: `fromNode2Feature`. |
| [package-info.java](package-info.java) | Package declaration/documentation; no executable class is declared. |

## Change guidance

- Follow the existing module extension contracts and reuse its helpers/configuration. Related project types imported here are linked below.

## Related project types imported here

| Type | Local consumers |
| --- | --- |
| [Feature](../../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/core/Feature.java) | `KnotWeaverMapper` |
| [ToggleDoctrine](../../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/core/ToggleDoctrine.java) | `KnotWeaverMapper` |
| [EstateScroll](../../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/property/EstateScroll.java) | `KnotWeaverMapper` |
| [Property](../../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/property/Property.java) | `KnotWeaverMapper` |
| [PropertyFactory](../../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/property/util/PropertyFactory.java) | `KnotWeaverMapper` |
| [MappingUtil](../../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/utils/MappingUtil.java) | `KnotWeaverMapper` |

## Related test entry points

- [dragon-rider/dragon-rider-store-knot-weaver/src/test/java/org/dragonrider/knotweaver/KnotWeaverMapperTest.java](../../../../../../test/java/org/dragonrider/knotweaver/KnotWeaverMapperTest.java).
