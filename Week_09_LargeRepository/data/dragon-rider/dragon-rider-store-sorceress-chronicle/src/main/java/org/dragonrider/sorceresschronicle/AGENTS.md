<!-- Hierarchical repository guide. Keep paths and responsibilities aligned with the source. -->
# Agent guide: dragon-rider/dragon-rider-store-sorceress-chronicle/src/main/java/org/dragonrider/sorceresschronicle

Backend connection, constants, mapping, or integration types. Partial Cassandra integration containing CQL schema/query resources, constants, a row mapper, and an exploratory test.

Parent context: [../AGENTS.md](../AGENTS.md). Owning module: [dragon-rider-store-sorceress-chronicle](../../../../../../AGENTS.md). Project overview: [architecture/build guide](../../../../../../../AGENTS.md).

## Immediate subdirectories

| Child guide | Responsibility | Original files below |
| --- | --- | ---: |
| [store/](store/AGENTS.md) | Empty structural placeholder at `dragon-rider-store-sorceress-chronicle/src/main/java/org/dragonrider/sorceresschronicle/store`; no implementation, tests, or resource files are supplied below it. | 0 |

## Direct files

| File | Responsibility and useful details |
| --- | --- |
| [SorceressChronicleConstants.java](SorceressChronicleConstants.java) | Shared names, keys, schema fields, or configuration constants for this integration. |
| [SorceressChronicleMapper.java](SorceressChronicleMapper.java) | Storage/domain conversion. Declaration: `public class SorceressChronicleMapper`. Methods: `mapFeature`, `mapFeaturePermissions`, `mapProperty`, `mapEvent`. |

## Change guidance

- Follow the existing module extension contracts and reuse its helpers/configuration. Related project types imported here are linked below.

## Related project types imported here

| Type | Local consumers |
| --- | --- |
| [Event](../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/audit/Event.java) | `SorceressChronicleMapper` |
| [Feature](../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/core/Feature.java) | `SorceressChronicleMapper` |
| [Property](../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/property/Property.java) | `SorceressChronicleMapper` |
| [PropertyFactory](../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/property/util/PropertyFactory.java) | `SorceressChronicleMapper` |
| [Util](../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/utils/Util.java) | `SorceressChronicleMapper` |
| [FeatureJsonParser](../../../../../../../dragon-rider-utils-json/src/main/java/org/dragonrider/utils/json/FeatureJsonParser.java) | `SorceressChronicleMapper` |
| [PropertyJsonParser](../../../../../../../dragon-rider-utils-json/src/main/java/org/dragonrider/utils/json/PropertyJsonParser.java) | `SorceressChronicleMapper` |
