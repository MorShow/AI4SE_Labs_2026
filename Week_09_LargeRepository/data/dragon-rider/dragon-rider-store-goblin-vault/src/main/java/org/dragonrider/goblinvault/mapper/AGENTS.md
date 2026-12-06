<!-- Hierarchical repository guide. Keep paths and responsibilities aligned with the source. -->
# Agent guide: dragon-rider/dragon-rider-store-goblin-vault/src/main/java/org/dragonrider/goblinvault/mapper

Backend-specific feature/property/event conversion and document/row mapping. HBase connection and schema support, row mappers, and feature/property/audit storage adapters.

Parent context: [../AGENTS.md](../AGENTS.md). Owning module: [dragon-rider-store-goblin-vault](../../../../../../../AGENTS.md). Project overview: [architecture/build guide](../../../../../../../../AGENTS.md).

This is a leaf directory; there are no child directories in the inspected snapshot.

## Direct files

| File | Responsibility and useful details |
| --- | --- |
| [GoblinVaultEventMapper.java](GoblinVaultEventMapper.java) | Storage/domain conversion. Declaration: `public class GoblinVaultEventMapper implements EventMapper<Put>`. Methods: `toStore`, `fromStore`. |
| [GoblinVaultFeatureMapper.java](GoblinVaultFeatureMapper.java) | Storage/domain conversion. Declaration: `public class GoblinVaultFeatureMapper implements FeatureMapper<Put>`. Methods: `toStore`, `fromStore`. |
| [GoblinVaultPropertyMapper.java](GoblinVaultPropertyMapper.java) | Storage/domain conversion. Declaration: `public class GoblinVaultPropertyMapper implements PropertyMapper<Put>`. Methods: `toStore`, `fromStore`. |

## Change guidance

- Preserve the core persistence contract and representation shape for feature permissions, groups, strategies, and custom properties.
- Use existing adapter contract suites from dragon-rider-test. Inspect stub/null-return paths before relying on an operation.

## Related project types imported here

| Type | Local consumers |
| --- | --- |
| [Event](../../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/audit/Event.java) | `GoblinVaultEventMapper` |
| [Feature](../../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/core/Feature.java) | `GoblinVaultFeatureMapper` |
| [EventMapper](../../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/mapper/EventMapper.java) | `GoblinVaultEventMapper` |
| [FeatureMapper](../../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/mapper/FeatureMapper.java) | `GoblinVaultFeatureMapper` |
| [PropertyMapper](../../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/mapper/PropertyMapper.java) | `GoblinVaultPropertyMapper` |
| [Property](../../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/property/Property.java) | `GoblinVaultFeatureMapper`, `GoblinVaultPropertyMapper` |
| [PropertyFactory](../../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/property/util/PropertyFactory.java) | `GoblinVaultPropertyMapper` |
| [JsonUtils](../../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/utils/JsonUtils.java) | `GoblinVaultFeatureMapper`, `GoblinVaultPropertyMapper` |
| [MappingUtil](../../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/utils/MappingUtil.java) | `GoblinVaultEventMapper` |
| [FeatureJsonParser](../../../../../../../../dragon-rider-utils-json/src/main/java/org/dragonrider/utils/json/FeatureJsonParser.java) | `GoblinVaultFeatureMapper`, `GoblinVaultPropertyMapper` |
| [PropertyJsonParser](../../../../../../../../dragon-rider-utils-json/src/main/java/org/dragonrider/utils/json/PropertyJsonParser.java) | `GoblinVaultFeatureMapper` |
