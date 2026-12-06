<!-- Hierarchical repository guide. Keep paths and responsibilities aligned with the source. -->
# Agent guide: dragon-rider/dragon-rider-store-titan-vault/src/test/java/org/dragonrider/titanvault/test

Test package and support fixtures for couchbase feature/property stores, connection and JSON document mapping; its event class is a view-query example rather than an EventRepository implementation.

Parent context: [../AGENTS.md](../AGENTS.md). Owning module: [dragon-rider-store-titan-vault](../../../../../../../AGENTS.md). Project overview: [architecture/build guide](../../../../../../../../AGENTS.md).

This is a leaf directory; there are no child directories in the inspected snapshot.

## Direct files

| File | Responsibility and useful details |
| --- | --- |
| [PropertyStoreTitanVaultTest.java](PropertyStoreTitanVaultTest.java) | Test subclass or test support; inherited coverage may come from its superclass. Declaration: `public class PropertyStoreTitanVaultTest extends PropertyStoreTestSupport`. Methods: `initPropertyStore`. Source includes TODO/FIXME notes. |
| [RelicVaultTitanVaultTest.java](RelicVaultTitanVaultTest.java) | Test subclass or test support; inherited coverage may come from its superclass. Declaration: `public class RelicVaultTitanVaultTest extends RelicVaultTestSupport`. Methods: `initStore`. |

## Change guidance

- Reuse the module test setup and shared contract superclasses; inspect inherited tests as well as local @Test methods.
- Keep referenced XML, SQL, properties, or backend fixtures aligned with test initialization. Integration naming and lifecycle are described in the module/project guides.

## Related project types imported here

| Type | Local consumers |
| --- | --- |
| [RelicVault](../../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/core/RelicVault.java) | `RelicVaultTitanVaultTest` |
| [PropertyStore](../../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/property/store/PropertyStore.java) | `PropertyStoreTitanVaultTest` |
| [TitanVaultConnection](../../../../../../main/java/org/dragonrider/titanvault/TitanVaultConnection.java) | `PropertyStoreTitanVaultTest`, `RelicVaultTitanVaultTest` |
| [PropertyStoreTitanVault](../../../../../../main/java/org/dragonrider/titanvault/store/PropertyStoreTitanVault.java) | `PropertyStoreTitanVaultTest` |
| [RelicVaultTitanVault](../../../../../../main/java/org/dragonrider/titanvault/store/RelicVaultTitanVault.java) | `RelicVaultTitanVaultTest` |
| [PropertyStoreTestSupport](../../../../../../../../dragon-rider-test/src/main/java/org/dragonrider/test/propertystore/PropertyStoreTestSupport.java) | `PropertyStoreTitanVaultTest` |
| [RelicVaultTestSupport](../../../../../../../../dragon-rider-test/src/main/java/org/dragonrider/test/store/RelicVaultTestSupport.java) | `RelicVaultTitanVaultTest` |
