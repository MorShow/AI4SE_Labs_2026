<!-- Hierarchical repository guide. Keep paths and responsibilities aligned with the source. -->
# Agent guide: dragon-rider/dragon-rider-store-knot-weaver/src/main/java/org/dragonrider/knotweaver/store

Persistence adapter implementations for this module. Neo4j graph feature/property stores, graph labels and relationships, Cypher constants, and node mapping.

Parent context: [../AGENTS.md](../AGENTS.md). Owning module: [dragon-rider-store-knot-weaver](../../../../../../../AGENTS.md). Project overview: [architecture/build guide](../../../../../../../../AGENTS.md).

This is a leaf directory; there are no child directories in the inspected snapshot.

## Direct files

| File | Responsibility and useful details |
| --- | --- |
| [package-info.java](package-info.java) | Package declaration/documentation; no executable class is declared. |
| [PropertyStoreKnotWeaver.java](PropertyStoreKnotWeaver.java) | Property persistence adapter. Declaration: `public class PropertyStoreKnotWeaver extends AbstractPropertyStore`. Methods: `existProperty`, `createProperty`, `readProperty`, `updateProperty`, `deleteProperty`, `readAllProperties`, `listPropertyNames`, `clear`, `createSchema`. 11 distinct public/protected method names in total. Source includes TODO/FIXME notes. Empty or null-only bodies include `createSchema`; inspect whether they are intentional no-ops or unfinished operations. |
| [RelicVaultKnotWeaver.java](RelicVaultKnotWeaver.java) | Feature persistence adapter/support. Declaration: `public class RelicVaultKnotWeaver extends AbstractRelicVault`. Methods: `exist`, `enable`, `disable`, `read`, `readAll`, `delete`, `grantRoleOnFeature`, `removeRoleFromFeature`, `update`, `create`. 21 distinct public/protected method names in total. |

## Change guidance

- Preserve the core persistence contract and representation shape for feature permissions, groups, strategies, and custom properties.
- Use existing adapter contract suites from dragon-rider-test. Inspect stub/null-return paths before relying on an operation.

## Related project types imported here

| Type | Local consumers |
| --- | --- |
| [Feature](../../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/core/Feature.java) | `RelicVaultKnotWeaver` |
| [ToggleDoctrine](../../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/core/ToggleDoctrine.java) | `RelicVaultKnotWeaver` |
| [FeatureAlreadyExistException](../../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/exception/FeatureAlreadyExistException.java) | `RelicVaultKnotWeaver` |
| [FeatureNotFoundException](../../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/exception/FeatureNotFoundException.java) | `RelicVaultKnotWeaver` |
| [PropertyAlreadyExistException](../../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/exception/PropertyAlreadyExistException.java) | `PropertyStoreKnotWeaver` |
| [Property](../../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/property/Property.java) | `PropertyStoreKnotWeaver`, `RelicVaultKnotWeaver` |
| [AbstractPropertyStore](../../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/property/store/AbstractPropertyStore.java) | `PropertyStoreKnotWeaver` |
| [PropertyStore](../../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/property/store/PropertyStore.java) | `PropertyStoreKnotWeaver` |
| [AbstractRelicVault](../../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/store/AbstractRelicVault.java) | `RelicVaultKnotWeaver` |
| [Util](../../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/utils/Util.java) | `PropertyStoreKnotWeaver`, `RelicVaultKnotWeaver` |
| [DragonRiderKnotWeaverLabels](../DragonRiderKnotWeaverLabels.java) | `PropertyStoreKnotWeaver`, `RelicVaultKnotWeaver` |
| [DragonRiderKnotWeaverRelationShips](../DragonRiderKnotWeaverRelationShips.java) | `RelicVaultKnotWeaver` |
| [KnotWeaverMapper](../mapper/KnotWeaverMapper.java) | `PropertyStoreKnotWeaver` |

## Related test entry points

- [dragon-rider/dragon-rider-store-knot-weaver/src/test/java/org/dragonrider/knotweaver/PropertyStoreKnotWeaverTest.java](../../../../../../test/java/org/dragonrider/knotweaver/PropertyStoreKnotWeaverTest.java).
- [dragon-rider/dragon-rider-store-knot-weaver/src/test/java/org/dragonrider/knotweaver/RelicVaultKnotWeaverLimitTest.java](../../../../../../test/java/org/dragonrider/knotweaver/RelicVaultKnotWeaverLimitTest.java).
- [dragon-rider/dragon-rider-store-knot-weaver/src/test/java/org/dragonrider/knotweaver/RelicVaultKnotWeaverSchemaTest.java](../../../../../../test/java/org/dragonrider/knotweaver/RelicVaultKnotWeaverSchemaTest.java).
- [dragon-rider/dragon-rider-store-knot-weaver/src/test/java/org/dragonrider/knotweaver/RelicVaultKnotWeaverTest.java](../../../../../../test/java/org/dragonrider/knotweaver/RelicVaultKnotWeaverTest.java).
