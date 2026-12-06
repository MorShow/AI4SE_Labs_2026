<!-- Hierarchical repository guide. Keep paths and responsibilities aligned with the source. -->
# Agent guide: dragon-rider/dragon-rider-core/src/main/java/org/dragonrider/mapper

Generic storage conversion contracts specialized for features, properties, and events.

Parent context: [../AGENTS.md](../AGENTS.md). Owning module: [dragon-rider-core](../../../../../../AGENTS.md). Project overview: [architecture/build guide](../../../../../../../AGENTS.md).

This is a leaf directory; there are no child directories in the inspected snapshot.

## Direct files

| File | Responsibility and useful details |
| --- | --- |
| [EventMapper.java](EventMapper.java) | Typed specialization of the generic Mapper contract for audit events; methods are inherited. |
| [FeatureMapper.java](FeatureMapper.java) | Typed specialization of the generic Mapper contract for features; methods are inherited. |
| [Mapper.java](Mapper.java) | Storage/domain conversion. Declaration: `public interface Mapper < JAVA_OBJ, STORE_OBJ >`. |
| [package-info.java](package-info.java) | Package declaration/documentation; no executable class is declared. |
| [PropertyMapper.java](PropertyMapper.java) | Typed specialization of the generic Mapper contract for properties; methods are inherited. |

## Change guidance

- Follow the existing module extension contracts and reuse its helpers/configuration. Related project types imported here are linked below.

## Related project types imported here

| Type | Local consumers |
| --- | --- |
| [Event](../audit/Event.java) | `EventMapper` |
| [Feature](../core/Feature.java) | `FeatureMapper` |
| [Property](../property/Property.java) | `PropertyMapper` |

## Related test entry points

- [dragon-rider/dragon-rider-store-knot-weaver/src/test/java/org/dragonrider/knotweaver/KnotWeaverMapperTest.java](../../../../../../../dragon-rider-store-knot-weaver/src/test/java/org/dragonrider/knotweaver/KnotWeaverMapperTest.java).
- [dragon-rider/dragon-rider-utils-json/src/test/java/org/dragonrider/utils/json/CustomObjectMapperTest.java](../../../../../../../dragon-rider-utils-json/src/test/java/org/dragonrider/utils/json/CustomObjectMapperTest.java).
