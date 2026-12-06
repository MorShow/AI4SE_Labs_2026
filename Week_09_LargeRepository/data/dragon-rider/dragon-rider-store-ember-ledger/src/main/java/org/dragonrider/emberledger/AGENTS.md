<!-- Hierarchical repository guide. Keep paths and responsibilities aligned with the source. -->
# Agent guide: dragon-rider/dragon-rider-store-ember-ledger/src/main/java/org/dragonrider/emberledger

Backend connection, constants, mapping, or integration types. Netflix Archaius dynamic-configuration integration, a polled source, and a property store built on the Commons Configuration adapter.

Parent context: [../AGENTS.md](../AGENTS.md). Owning module: [dragon-rider-store-ember-ledger](../../../../../../AGENTS.md). Project overview: [architecture/build guide](../../../../../../../AGENTS.md).

This is a leaf directory; there are no child directories in the inspected snapshot.

## Direct files

| File | Responsibility and useful details |
| --- | --- |
| [DragonRiderPolledConfigurationSource.java](DragonRiderPolledConfigurationSource.java) | Archaius polled-configuration source backed by DragonRider properties. Methods: `poll`. 3 distinct public/protected method names in total. |
| [PropertyStoreEmberLedger.java](PropertyStoreEmberLedger.java) | Property persistence adapter. Declaration: `public class PropertyStoreEmberLedger extends PropertyStoreGuildCharter`. |

## Change guidance

- Follow the existing module extension contracts and reuse its helpers/configuration. Related project types imported here are linked below.

## Related project types imported here

| Type | Local consumers |
| --- | --- |
| [Property](../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/property/Property.java) | `DragonRiderPolledConfigurationSource` |
| [PropertyStore](../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/property/store/PropertyStore.java) | `DragonRiderPolledConfigurationSource`, `PropertyStoreEmberLedger` |
| [DragonCharter](../../../../../../../dragon-rider-store-guild-charter/src/main/java/org/dragonrider/commonsconf/DragonCharter.java) | `PropertyStoreEmberLedger` |
| [PropertyStoreGuildCharter](../../../../../../../dragon-rider-store-guild-charter/src/main/java/org/dragonrider/commonsconf/PropertyStoreGuildCharter.java) | `PropertyStoreEmberLedger` |

## Related test entry points

- [dragon-rider/dragon-rider-store-ember-ledger/src/test/java/org/dragonrider/emberledger/PropertyStoreEmberLedgerCommonsConfTest.java](../../../../../test/java/org/dragonrider/emberledger/PropertyStoreEmberLedgerCommonsConfTest.java).
- [dragon-rider/dragon-rider-store-ember-ledger/src/test/java/org/dragonrider/emberledger/PropertyStoreEmberLedgerPolledSourceTest.java](../../../../../test/java/org/dragonrider/emberledger/PropertyStoreEmberLedgerPolledSourceTest.java).
