<!-- Hierarchical repository guide. Keep paths and responsibilities aligned with the source. -->
# Agent guide: dragon-rider/dragon-rider-store-wyvern-spring/src/test/java/org/dragonrider/wyvernspring/store

Test package for feature/property store operations, shared adapter contracts, schema setup, and error handling in dragon-rider-store-wyvern-spring.

Parent context: [../AGENTS.md](../AGENTS.md). Owning module: [dragon-rider-store-wyvern-spring](../../../../../../../AGENTS.md). Project overview: [architecture/build guide](../../../../../../../../AGENTS.md).

This is a leaf directory; there are no child directories in the inspected snapshot.

## Direct files

| File | Responsibility and useful details |
| --- | --- |
| [EventRepositoryWyvernSpringTest.java](EventRepositoryWyvernSpringTest.java) | JUnit test class with 1 local @Test method. Declaration: `public class EventRepositoryWyvernSpringTest extends EventRepositoryTestSupport`. Methods: `tearDown`, `initRepository`, `testSaveEventUnit`. 4 distinct public/protected method names in total. Empty or null-only bodies include `testSaveEventUnit`; inspect whether they are intentional no-ops or unfinished operations. |
| [PropertyStoreWyvernSpringTest.java](PropertyStoreWyvernSpringTest.java) | Test subclass or test support; inherited coverage may come from its superclass. Declaration: `public class PropertyStoreWyvernSpringTest extends PropertyStoreTestSupport`. Methods: `tearDown`, `initPropertyStore`, `readAllProperties`. 4 distinct public/protected method names in total. Empty or null-only bodies include `readAllProperties`; inspect whether they are intentional no-ops or unfinished operations. |
| [RelicVaultWyvernSpringTest.java](RelicVaultWyvernSpringTest.java) | Test subclass or test support; inherited coverage may come from its superclass. Declaration: `public class RelicVaultWyvernSpringTest extends RelicVaultTestSupport`. Methods: `tearDown`, `enablePause`, `initStore`. 4 distinct public/protected method names in total. |

## Change guidance

- Reuse the module test setup and shared contract superclasses; inspect inherited tests as well as local @Test methods.
- Keep referenced XML, SQL, properties, or backend fixtures aligned with test initialization. Integration naming and lifecycle are described in the module/project guides.

## Related project types imported here

| Type | Local consumers |
| --- | --- |
| [EventRepository](../../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/audit/repository/EventRepository.java) | `EventRepositoryWyvernSpringTest` |
| [RelicVault](../../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/core/RelicVault.java) | `RelicVaultWyvernSpringTest` |
| [PropertyStore](../../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/property/store/PropertyStore.java) | `PropertyStoreWyvernSpringTest` |
| [WyvernSpringConnection](../../../../../../main/java/org/dragonrider/wyvernspring/WyvernSpringConnection.java) | `EventRepositoryWyvernSpringTest`, `PropertyStoreWyvernSpringTest`, `RelicVaultWyvernSpringTest` |
| [WyvernSpringConnectionMode](../../../../../../main/java/org/dragonrider/wyvernspring/WyvernSpringConnectionMode.java) | `EventRepositoryWyvernSpringTest`, `PropertyStoreWyvernSpringTest`, `RelicVaultWyvernSpringTest` |
| [EmbeddedWyvernSpringServer](../server/EmbeddedWyvernSpringServer.java) | `EventRepositoryWyvernSpringTest`, `PropertyStoreWyvernSpringTest`, `RelicVaultWyvernSpringTest` |
| [EventRepositoryTestSupport](../../../../../../../../dragon-rider-test/src/main/java/org/dragonrider/test/audit/EventRepositoryTestSupport.java) | `EventRepositoryWyvernSpringTest` |
| [PropertyStoreTestSupport](../../../../../../../../dragon-rider-test/src/main/java/org/dragonrider/test/propertystore/PropertyStoreTestSupport.java) | `PropertyStoreWyvernSpringTest` |
| [RelicVaultTestSupport](../../../../../../../../dragon-rider-test/src/main/java/org/dragonrider/test/store/RelicVaultTestSupport.java) | `RelicVaultWyvernSpringTest` |
