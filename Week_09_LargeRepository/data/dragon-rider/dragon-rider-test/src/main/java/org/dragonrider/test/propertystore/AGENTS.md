<!-- Hierarchical repository guide. Keep paths and responsibilities aligned with the source. -->
# Agent guide: dragon-rider/dragon-rider-test/src/main/java/org/dragonrider/test/propertystore

Reusable property-store contract suite for validation, CRUD, fixed values, imports, and clearing.

Parent context: [../AGENTS.md](../AGENTS.md). Owning module: [dragon-rider-test](../../../../../../../AGENTS.md). Project overview: [architecture/build guide](../../../../../../../../AGENTS.md).

This is a leaf directory; there are no child directories in the inspected snapshot.

## Direct files

| File | Responsibility and useful details |
| --- | --- |
| [package-info.java](package-info.java) | Package declaration/documentation; no executable class is declared. |
| [PropertyStoreTestSupport.java](PropertyStoreTestSupport.java) | Published reusable JUnit contract suite. Declaration: `public abstract class PropertyStoreTestSupport`. Methods: `initPropertyStore`, `existKONull`, `existKOEmpty`, `existfalse`, `addPropertyOKsimple`, `addPropertyOKLogLevel`, `addPropertyOKDate`, `addPropertyKOAlreadyExist`, `addPropertyKONull`, `readOK`. 32 distinct public/protected method names in total. |

## Change guidance

- Preserve the core persistence contract and representation shape for feature permissions, groups, strategies, and custom properties.
- Use existing adapter contract suites from dragon-rider-test. Inspect stub/null-return paths before relying on an operation.

## Related project types imported here

| Type | Local consumers |
| --- | --- |
| [DragonRider](../../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/DragonRider.java) | `PropertyStoreTestSupport` |
| [RelicVault](../../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/core/RelicVault.java) | `PropertyStoreTestSupport` |
| [PropertyAlreadyExistException](../../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/exception/PropertyAlreadyExistException.java) | `PropertyStoreTestSupport` |
| [PropertyNotFoundException](../../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/exception/PropertyNotFoundException.java) | `PropertyStoreTestSupport` |
| [EstateScroll](../../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/property/EstateScroll.java) | `PropertyStoreTestSupport` |
| [Property](../../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/property/Property.java) | `PropertyStoreTestSupport` |
| [PropertyDate](../../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/property/PropertyDate.java) | `PropertyStoreTestSupport` |
| [PropertyLogLevel](../../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/property/PropertyLogLevel.java) | `PropertyStoreTestSupport` |
| [PropertyStore](../../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/property/store/PropertyStore.java) | `PropertyStoreTestSupport` |
| [InMemoryRelicVault](../../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/store/InMemoryRelicVault.java) | `PropertyStoreTestSupport` |
