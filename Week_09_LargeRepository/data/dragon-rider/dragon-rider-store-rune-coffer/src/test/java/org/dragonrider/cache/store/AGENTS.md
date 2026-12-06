<!-- Hierarchical repository guide. Keep paths and responsibilities aligned with the source. -->
# Agent guide: dragon-rider/dragon-rider-store-rune-coffer/src/test/java/org/dragonrider/cache/store

Test package for feature/property store operations, shared adapter contracts, schema setup, and error handling in dragon-rider-store-rune-coffer.

Parent context: [../AGENTS.md](../AGENTS.md). Owning module: [dragon-rider-store-rune-coffer](../../../../../../../AGENTS.md). Project overview: [architecture/build guide](../../../../../../../../AGENTS.md).

This is a leaf directory; there are no child directories in the inspected snapshot.

## Direct files

| File | Responsibility and useful details |
| --- | --- |
| [RelicVaultRuneCofferTest.java](RelicVaultRuneCofferTest.java) | JUnit test class with 83 local @Test methods. Declaration: `public class RelicVaultRuneCofferTest`. Methods: `initStore`, `cleanStore`, `testStoreHasBeenInitialized`, `testReadAllFeatures`, `testReadNull`, `testReadEmpty`, `testReadNotExist`, `testReadFullFeature`, `testEnableNull`, `testEnableEmpty`. 86 distinct public/protected method names in total. |
| [RelicVaultRuneCofferTestRICache.java](RelicVaultRuneCofferTestRICache.java) | Test fixture, example, or helper used by this module tests. Declaration: `public class RelicVaultRuneCofferTestRICache extends RelicVaultTestSupport`. Methods: `initStore`, `cleanStore`. |

## Change guidance

- Reuse the module test setup and shared contract superclasses; inspect inherited tests as well as local @Test methods.
- Keep referenced XML, SQL, properties, or backend fixtures aligned with test initialization. Integration naming and lifecycle are described in the module/project guides.

## Related project types imported here

| Type | Local consumers |
| --- | --- |
| [DragonRider](../../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/DragonRider.java) | `RelicVaultRuneCofferTest` |
| [Feature](../../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/core/Feature.java) | `RelicVaultRuneCofferTest`, `RelicVaultRuneCofferTestRICache` |
| [RelicVault](../../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/core/RelicVault.java) | `RelicVaultRuneCofferTest`, `RelicVaultRuneCofferTestRICache` |
| [ToggleDoctrine](../../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/core/ToggleDoctrine.java) | `RelicVaultRuneCofferTest` |
| [FeatureAlreadyExistException](../../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/exception/FeatureAlreadyExistException.java) | `RelicVaultRuneCofferTest` |
| [FeatureNotFoundException](../../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/exception/FeatureNotFoundException.java) | `RelicVaultRuneCofferTest` |
| [GroupNotFoundException](../../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/exception/GroupNotFoundException.java) | `RelicVaultRuneCofferTest` |
| [EstateScroll](../../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/property/EstateScroll.java) | `RelicVaultRuneCofferTest` |
| [PropertyInt](../../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/property/PropertyInt.java) | `RelicVaultRuneCofferTest` |
| [InMemoryRelicVault](../../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/store/InMemoryRelicVault.java) | `RelicVaultRuneCofferTest` |
| [PonderationStrategy](../../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/strategy/PonderationStrategy.java) | `RelicVaultRuneCofferTest` |
| [Util](../../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/utils/Util.java) | `RelicVaultRuneCofferTest` |
| [RelicVaultRuneCoffer](../../../../../../main/java/org/dragonrider/store/RelicVaultRuneCoffer.java) | `RelicVaultRuneCofferTest`, `RelicVaultRuneCofferTestRICache` |
| [AssertDragonRider](../../../../../../../../dragon-rider-test/src/main/java/org/dragonrider/test/AssertDragonRider.java) | `RelicVaultRuneCofferTest` |
| [RelicVaultTestSupport](../../../../../../../../dragon-rider-test/src/main/java/org/dragonrider/test/store/RelicVaultTestSupport.java) | `RelicVaultRuneCofferTestRICache` |
