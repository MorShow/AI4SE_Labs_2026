<!-- Hierarchical repository guide. Keep paths and responsibilities aligned with the source. -->
# Agent guide: dragon-rider/dragon-rider-store-council-seal/src/main/java/org/dragonrider/councilseal/store

Persistence adapter implementations for this module. Consul key/value feature and property stores built on the core KeyValueDriver abstraction.

Parent context: [../AGENTS.md](../AGENTS.md). Owning module: [dragon-rider-store-council-seal](../../../../../../../AGENTS.md). Project overview: [architecture/build guide](../../../../../../../../AGENTS.md).

This is a leaf directory; there are no child directories in the inspected snapshot.

## Direct files

| File | Responsibility and useful details |
| --- | --- |
| [package-info.java](package-info.java) | Package declaration/documentation; no executable class is declared. |
| [PropertyStoreCouncilSeal.java](PropertyStoreCouncilSeal.java) | Property persistence adapter. Declaration: `public class PropertyStoreCouncilSeal extends KeyValuePropertyStore < String >`. |
| [RelicVaultCouncilSeal.java](RelicVaultCouncilSeal.java) | Feature persistence adapter/support. Declaration: `public class RelicVaultCouncilSeal extends KeyValueRelicVault < String >`. |

## Change guidance

- Preserve the core persistence contract and representation shape for feature permissions, groups, strategies, and custom properties.
- Use existing adapter contract suites from dragon-rider-test. Inspect stub/null-return paths before relying on an operation.

## Related project types imported here

| Type | Local consumers |
| --- | --- |
| [RelicVault](../../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/core/RelicVault.java) | `RelicVaultCouncilSeal` |
| [PropertyStore](../../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/property/store/PropertyStore.java) | `PropertyStoreCouncilSeal` |
| [KeyValuePropertyStore](../../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/store/kv/KeyValuePropertyStore.java) | `PropertyStoreCouncilSeal` |
| [KeyValueRelicVault](../../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/store/kv/KeyValueRelicVault.java) | `RelicVaultCouncilSeal` |
| [CouncilSealConnection](../CouncilSealConnection.java) | `PropertyStoreCouncilSeal`, `RelicVaultCouncilSeal` |
| [JsonStringFeatureMapper](../../../../../../../../dragon-rider-utils-json/src/main/java/org/dragonrider/utils/mapping/JsonStringFeatureMapper.java) | `RelicVaultCouncilSeal` |
| [JsonStringPropertyMapper](../../../../../../../../dragon-rider-utils-json/src/main/java/org/dragonrider/utils/mapping/JsonStringPropertyMapper.java) | `PropertyStoreCouncilSeal` |

## Related test entry points

- [dragon-rider/dragon-rider-store-council-seal/src/test/java/org/dragonrider/cache/store/PropertyStoreCouncilSealEmbeddedTest.java](../../../../../../test/java/org/dragonrider/cache/store/PropertyStoreCouncilSealEmbeddedTest.java).
- [dragon-rider/dragon-rider-store-council-seal/src/test/java/org/dragonrider/cache/store/RelicVaultCouncilSealEmbeddedTest.java](../../../../../../test/java/org/dragonrider/cache/store/RelicVaultCouncilSealEmbeddedTest.java).
- [dragon-rider/dragon-rider-store-council-seal/src/test/java/org/dragonrider/cache/store/it/PropertyStoreCouncilSealTestIT.java](../../../../../../test/java/org/dragonrider/cache/store/it/PropertyStoreCouncilSealTestIT.java).
- [dragon-rider/dragon-rider-store-council-seal/src/test/java/org/dragonrider/cache/store/it/RelicVaultCouncilSealTestIT.java](../../../../../../test/java/org/dragonrider/cache/store/it/RelicVaultCouncilSealTestIT.java).
