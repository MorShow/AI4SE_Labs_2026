<!-- Hierarchical repository guide. Keep paths and responsibilities aligned with the source. -->
# Agent guide: dragon-rider/dragon-rider-store-titan-vault/src/main/java/org/dragonrider/titanvault/mapper

Backend-specific feature/property/event conversion and document/row mapping. Couchbase feature/property stores, connection and JSON document mapping; its event class is a view-query example rather than an EventRepository implementation.

Parent context: [../AGENTS.md](../AGENTS.md). Owning module: [dragon-rider-store-titan-vault](../../../../../../../AGENTS.md). Project overview: [architecture/build guide](../../../../../../../../AGENTS.md).

This is a leaf directory; there are no child directories in the inspected snapshot.

## Direct files

| File | Responsibility and useful details |
| --- | --- |
| [FeatureTitanVaultMapper.java](FeatureTitanVaultMapper.java) | Maps Feature to/from Couchbase JSON documents. Methods: `fromStore`, `toStore`. |
| [PropertyTitanVaultMapper.java](PropertyTitanVaultMapper.java) | Maps Property to/from Couchbase JSON documents. Methods: `fromStore`, `toStore`. |

## Change guidance

- Preserve the core persistence contract and representation shape for feature permissions, groups, strategies, and custom properties.
- Use existing adapter contract suites from dragon-rider-test. Inspect stub/null-return paths before relying on an operation.

## Related project types imported here

| Type | Local consumers |
| --- | --- |
| [Feature](../../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/core/Feature.java) | `FeatureTitanVaultMapper` |
| [FeatureAccessException](../../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/exception/FeatureAccessException.java) | `FeatureTitanVaultMapper`, `PropertyTitanVaultMapper` |
| [FeatureMapper](../../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/mapper/FeatureMapper.java) | `FeatureTitanVaultMapper` |
| [PropertyMapper](../../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/mapper/PropertyMapper.java) | `PropertyTitanVaultMapper` |
| [Property](../../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/property/Property.java) | `PropertyTitanVaultMapper` |
| [FeatureJsonParser](../../../../../../../../dragon-rider-utils-json/src/main/java/org/dragonrider/utils/json/FeatureJsonParser.java) | `FeatureTitanVaultMapper` |
| [PropertyJsonParser](../../../../../../../../dragon-rider-utils-json/src/main/java/org/dragonrider/utils/json/PropertyJsonParser.java) | `PropertyTitanVaultMapper` |
