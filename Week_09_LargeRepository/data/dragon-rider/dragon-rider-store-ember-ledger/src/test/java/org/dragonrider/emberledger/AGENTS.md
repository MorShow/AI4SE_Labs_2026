<!-- Hierarchical repository guide. Keep paths and responsibilities aligned with the source. -->
# Agent guide: dragon-rider/dragon-rider-store-ember-ledger/src/test/java/org/dragonrider/emberledger

Test package and support fixtures for netflix Archaius dynamic-configuration integration, a polled source, and a property store built on the Commons Configuration adapter.

Parent context: [../AGENTS.md](../AGENTS.md). Owning module: [dragon-rider-store-ember-ledger](../../../../../../AGENTS.md). Project overview: [architecture/build guide](../../../../../../../AGENTS.md).

This is a leaf directory; there are no child directories in the inspected snapshot.

## Direct files

| File | Responsibility and useful details |
| --- | --- |
| [PropertyStoreAsEmberLedgerInputTest.java](PropertyStoreAsEmberLedgerInputTest.java) | JUnit test class with 1 local @Test method. Declaration: `public class PropertyStoreAsEmberLedgerInputTest`. Methods: `initArchauisWithDragonRider`, `readPropertyInEmberLedgerFromDragonRider`. |
| [PropertyStoreEmberLedgerCommonsConfTest.java](PropertyStoreEmberLedgerCommonsConfTest.java) | JUnit test class with 6 local @Test methods. Declaration: `public class PropertyStoreEmberLedgerCommonsConfTest extends PropertyStoreTestSupport`. Methods: `initPropertyStore`, `testInitPropertyStore2`, `initializationKO`, `updateKOInvalidValue`, `updateOKProperties`, `readOKFixed`, `updateOK`. |
| [PropertyStoreEmberLedgerPolledSourceTest.java](PropertyStoreEmberLedgerPolledSourceTest.java) | JUnit test class with 5 local @Test methods. Declaration: `public class PropertyStoreEmberLedgerPolledSourceTest extends PropertyStoreTestSupport`. Methods: `initArchauis`, `testPollInvalid`, `initPropertyStore`, `updateKOInvalidValue`, `updateOKProperties`, `readOKFixed`, `updateOK`. |

## Change guidance

- Reuse the module test setup and shared contract superclasses; inspect inherited tests as well as local @Test methods.
- Keep referenced XML, SQL, properties, or backend fixtures aligned with test initialization. Integration naming and lifecycle are described in the module/project guides.

## Related project types imported here

| Type | Local consumers |
| --- | --- |
| [Property](../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/property/Property.java) | `PropertyStoreEmberLedgerCommonsConfTest`, `PropertyStoreEmberLedgerPolledSourceTest` |
| [PropertyLogLevel](../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/property/PropertyLogLevel.java) | `PropertyStoreEmberLedgerCommonsConfTest`, `PropertyStoreEmberLedgerPolledSourceTest` |
| [InMemoryPropertyStore](../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/property/store/InMemoryPropertyStore.java) | `PropertyStoreAsEmberLedgerInputTest`, `PropertyStoreEmberLedgerCommonsConfTest`, `PropertyStoreEmberLedgerPolledSourceTest` |
| [PropertyStore](../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/property/store/PropertyStore.java) | `PropertyStoreAsEmberLedgerInputTest`, `PropertyStoreEmberLedgerCommonsConfTest`, `PropertyStoreEmberLedgerPolledSourceTest` |
| [DragonCharter](../../../../../../../dragon-rider-store-guild-charter/src/main/java/org/dragonrider/commonsconf/DragonCharter.java) | `PropertyStoreEmberLedgerCommonsConfTest` |
| [PropertyStoreGuildCharter](../../../../../../../dragon-rider-store-guild-charter/src/main/java/org/dragonrider/commonsconf/PropertyStoreGuildCharter.java) | `PropertyStoreEmberLedgerCommonsConfTest` |
| [PropertyStoreTestSupport](../../../../../../../dragon-rider-test/src/main/java/org/dragonrider/test/propertystore/PropertyStoreTestSupport.java) | `PropertyStoreEmberLedgerCommonsConfTest`, `PropertyStoreEmberLedgerPolledSourceTest` |
