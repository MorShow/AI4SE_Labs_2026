<!-- Hierarchical repository guide. Keep paths and responsibilities aligned with the source. -->
# Agent guide: dragon-rider/dragon-rider-store-goblin-vault/src/test/java/org/dragonrider/goblinvault

Test package and support fixtures for hBase connection and schema support, row mappers, and feature/property/audit storage adapters.

Parent context: [../AGENTS.md](../AGENTS.md). Owning module: [dragon-rider-store-goblin-vault](../../../../../../AGENTS.md). Project overview: [architecture/build guide](../../../../../../../AGENTS.md).

This is a leaf directory; there are no child directories in the inspected snapshot.

## Direct files

| File | Responsibility and useful details |
| --- | --- |
| [EventRepositoryGoblinVaultTest.java](EventRepositoryGoblinVaultTest.java) | Test subclass or test support; inherited coverage may come from its superclass. Declaration: `public class EventRepositoryGoblinVaultTest extends EventRepositoryTestSupport`. Methods: `initRepository`. |
| [PropertyStoreGoblinVaultTest.java](PropertyStoreGoblinVaultTest.java) | JUnit test class with 1 local @Test method. Declaration: `public class PropertyStoreGoblinVaultTest extends PropertyStoreTestSupport`. Methods: `initPropertyStore`, `testCreateSchema`. |
| [RelicVaultGoblinVaultTest.java](RelicVaultGoblinVaultTest.java) | Test subclass or test support; inherited coverage may come from its superclass. Declaration: `public class RelicVaultGoblinVaultTest extends RelicVaultTestSupport`. Methods: `initStore`. |

## Change guidance

- Reuse the module test setup and shared contract superclasses; inspect inherited tests as well as local @Test methods.
- Keep referenced XML, SQL, properties, or backend fixtures aligned with test initialization. Integration naming and lifecycle are described in the module/project guides.

## Related project types imported here

| Type | Local consumers |
| --- | --- |
| [EventRepository](../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/audit/repository/EventRepository.java) | `EventRepositoryGoblinVaultTest` |
| [RelicVault](../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/core/RelicVault.java) | `RelicVaultGoblinVaultTest` |
| [PropertyStore](../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/property/store/PropertyStore.java) | `PropertyStoreGoblinVaultTest` |
| [EventRepositoryGoblinVault](../../../../../main/java/org/dragonrider/goblinvault/store/EventRepositoryGoblinVault.java) | `EventRepositoryGoblinVaultTest` |
| [PropertyStoreGoblinVault](../../../../../main/java/org/dragonrider/goblinvault/store/PropertyStoreGoblinVault.java) | `PropertyStoreGoblinVaultTest` |
| [RelicVaultGoblinVault](../../../../../main/java/org/dragonrider/goblinvault/store/RelicVaultGoblinVault.java) | `RelicVaultGoblinVaultTest` |
| [EventRepositoryTestSupport](../../../../../../../dragon-rider-test/src/main/java/org/dragonrider/test/audit/EventRepositoryTestSupport.java) | `EventRepositoryGoblinVaultTest` |
| [PropertyStoreTestSupport](../../../../../../../dragon-rider-test/src/main/java/org/dragonrider/test/propertystore/PropertyStoreTestSupport.java) | `PropertyStoreGoblinVaultTest` |
| [RelicVaultTestSupport](../../../../../../../dragon-rider-test/src/main/java/org/dragonrider/test/store/RelicVaultTestSupport.java) | `RelicVaultGoblinVaultTest` |
