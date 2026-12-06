<!-- Hierarchical repository guide. Keep paths and responsibilities aligned with the source. -->
# Agent guide: dragon-rider/dragon-rider-store-wyvern-spring/src/main/java/org/dragonrider/wyvernspring

Backend connection, constants, mapping, or integration types. Elasticsearch/Jest connection and query support, Gson converters, and feature/property/event stores.

Parent context: [../AGENTS.md](../AGENTS.md). Owning module: [dragon-rider-store-wyvern-spring](../../../../../../AGENTS.md). Project overview: [architecture/build guide](../../../../../../../AGENTS.md).

## Immediate subdirectories

| Child guide | Responsibility | Original files below |
| --- | --- | ---: |
| [store/](store/AGENTS.md) | Persistence adapter implementations for this module. Elasticsearch/Jest connection and query support, Gson converters, and feature/property/event stores. | 3 |

## Direct files

| File | Responsibility and useful details |
| --- | --- |
| [FeatureConverter.java](FeatureConverter.java) | Gson serializer/deserializer for feature documents in the Elasticsearch integration. Methods: `serialize`, `deserialize`. Empty or null-only bodies include `fromJson`, `Gson`; inspect whether they are intentional no-ops or unfinished operations. |
| [PropertyConverter.java](PropertyConverter.java) | Gson serializer/deserializer for typed property documents in the Elasticsearch integration. Methods: `serialize`, `deserialize`. |
| [WyvernSpringConnection.java](WyvernSpringConnection.java) | Backend connection/client configuration and lifecycle support. Methods: `execute`, `search`. 12 distinct public/protected method names in total. Empty or null-only bodies include `catch`; inspect whether they are intentional no-ops or unfinished operations. |
| [WyvernSpringConnectionMode.java](WyvernSpringConnectionMode.java) | Elasticsearch connection-mode choices. |
| [WyvernSpringConstants.java](WyvernSpringConstants.java) | Shared names, keys, schema fields, or configuration constants for this integration. |
| [WyvernSpringQueryBuilder.java](WyvernSpringQueryBuilder.java) | Builds Elasticsearch queries for persistence and audit filtering. Methods: `queryFlushIndex`, `queryGetFeatureById`, `queryCreateFeature`, `queryReadAllFeatures`, `queryDeleteFeature`, `queryUpdateFeature`, `updateStatus`, `queryUpdateStatusWithTechId`, `queryEnableWithTechId`, `queryDisableWithTechId`. 31 distinct public/protected method names in total. |

## Change guidance

- Follow the existing module extension contracts and reuse its helpers/configuration. Related project types imported here are linked below.

## Related project types imported here

| Type | Local consumers |
| --- | --- |
| [Event](../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/audit/Event.java) | `WyvernSpringQueryBuilder` |
| [EventConstants](../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/audit/EventConstants.java) | `WyvernSpringQueryBuilder` |
| [EventQueryDefinition](../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/audit/EventQueryDefinition.java) | `WyvernSpringQueryBuilder` |
| [Feature](../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/core/Feature.java) | `FeatureConverter`, `WyvernSpringConnection`, `WyvernSpringQueryBuilder` |
| [FeatureAccessException](../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/exception/FeatureAccessException.java) | `WyvernSpringConnection` |
| [Property](../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/property/Property.java) | `FeatureConverter`, `PropertyConverter`, `WyvernSpringConnection`, `WyvernSpringQueryBuilder` |
| [PropertyFactory](../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/property/util/PropertyFactory.java) | `FeatureConverter`, `PropertyConverter` |
| [MappingUtil](../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/utils/MappingUtil.java) | `FeatureConverter` |
| [Util](../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/utils/Util.java) | `WyvernSpringConnection` |
