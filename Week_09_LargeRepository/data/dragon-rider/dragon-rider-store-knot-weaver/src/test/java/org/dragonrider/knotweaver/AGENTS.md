<!-- Hierarchical repository guide. Keep paths and responsibilities aligned with the source. -->
# Agent guide: dragon-rider/dragon-rider-store-knot-weaver/src/test/java/org/dragonrider/knotweaver

Test package and support fixtures for neo4j graph feature/property stores, graph labels and relationships, Cypher constants, and node mapping.

Parent context: [../AGENTS.md](../AGENTS.md). Owning module: [dragon-rider-store-knot-weaver](../../../../../../AGENTS.md). Project overview: [architecture/build guide](../../../../../../../AGENTS.md).

This is a leaf directory; there are no child directories in the inspected snapshot.

## Direct files

| File | Responsibility and useful details |
| --- | --- |
| [KnotWeaverMapperTest.java](KnotWeaverMapperTest.java) | JUnit test class with 4 local @Test methods. Declaration: `public class KnotWeaverMapperTest`. Methods: `testNeo`, `fromNode2PropertyNoName`, `fromNode2PropertyNoValue`, `testRelationShips`. |
| [PropertyStoreKnotWeaverTest.java](PropertyStoreKnotWeaverTest.java) | JUnit test class with 1 local @Test method. Declaration: `public class PropertyStoreKnotWeaverTest extends PropertyStoreTestSupport`. Methods: `prepareTestDatabase`, `testDefaultInit`, `destroyTestDatabase`, `initPropertyStore`. |
| [RelicVaultKnotWeaverLimitTest.java](RelicVaultKnotWeaverLimitTest.java) | JUnit test class with 4 local @Test methods. Declaration: `public class RelicVaultKnotWeaverLimitTest`. Methods: `prepareTestDatabase`, `testDefaultInit`, `testDeleteLastElement`, `testChangeGroup`, `testRemoveFromInvalidGroup`, `destroyTestDatabase`. |
| [RelicVaultKnotWeaverSchemaTest.java](RelicVaultKnotWeaverSchemaTest.java) | JUnit test class with 1 local @Test method. Declaration: `public class RelicVaultKnotWeaverSchemaTest`. Methods: `prepareTestDatabase`, `destroyTestDatabase`, `testCreateSchema`. |
| [RelicVaultKnotWeaverTest.java](RelicVaultKnotWeaverTest.java) | Test subclass or test support; inherited coverage may come from its superclass. Declaration: `public class RelicVaultKnotWeaverTest extends RelicVaultTestSupport`. Methods: `prepareTestDatabase`, `destroyTestDatabase`, `initStore`. |

## Change guidance

- Reuse the module test setup and shared contract superclasses; inspect inherited tests as well as local @Test methods.
- Keep referenced XML, SQL, properties, or backend fixtures aligned with test initialization. Integration naming and lifecycle are described in the module/project guides.

## Related project types imported here

| Type | Local consumers |
| --- | --- |
| [Feature](../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/core/Feature.java) | `RelicVaultKnotWeaverLimitTest` |
| [RelicVault](../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/core/RelicVault.java) | `RelicVaultKnotWeaverSchemaTest`, `RelicVaultKnotWeaverTest` |
| [ToggleDoctrine](../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/core/ToggleDoctrine.java) | `RelicVaultKnotWeaverLimitTest` |
| [GroupNotFoundException](../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/exception/GroupNotFoundException.java) | `RelicVaultKnotWeaverLimitTest` |
| [EstateScroll](../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/property/EstateScroll.java) | `RelicVaultKnotWeaverLimitTest` |
| [Property](../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/property/Property.java) | `RelicVaultKnotWeaverLimitTest` |
| [PropertyStore](../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/property/store/PropertyStore.java) | `PropertyStoreKnotWeaverTest` |
| [PonderationStrategy](../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/strategy/PonderationStrategy.java) | `RelicVaultKnotWeaverLimitTest` |
| [Util](../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/utils/Util.java) | `KnotWeaverMapperTest` |
| [KnotWeaverMapper](../../../../../main/java/org/dragonrider/knotweaver/mapper/KnotWeaverMapper.java) | `KnotWeaverMapperTest` |
| [PropertyStoreKnotWeaver](../../../../../main/java/org/dragonrider/knotweaver/store/PropertyStoreKnotWeaver.java) | `PropertyStoreKnotWeaverTest` |
| [RelicVaultKnotWeaver](../../../../../main/java/org/dragonrider/knotweaver/store/RelicVaultKnotWeaver.java) | `RelicVaultKnotWeaverLimitTest`, `RelicVaultKnotWeaverSchemaTest`, `RelicVaultKnotWeaverTest` |
| [PropertyStoreTestSupport](../../../../../../../dragon-rider-test/src/main/java/org/dragonrider/test/propertystore/PropertyStoreTestSupport.java) | `PropertyStoreKnotWeaverTest` |
| [RelicVaultTestSupport](../../../../../../../dragon-rider-test/src/main/java/org/dragonrider/test/store/RelicVaultTestSupport.java) | `RelicVaultKnotWeaverTest` |
