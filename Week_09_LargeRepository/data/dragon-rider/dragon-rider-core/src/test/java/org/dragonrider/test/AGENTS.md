<!-- Hierarchical repository guide. Keep paths and responsibilities aligned with the source. -->
# Agent guide: dragon-rider/dragon-rider-core/src/test/java/org/dragonrider/test

Test package and support fixtures for feature-toggle API, domain contracts, typed properties, in-memory and JDBC stores, XML configuration, strategies, caching, authorization, and audit infrastructure.

Parent context: [../AGENTS.md](../AGENTS.md). Owning module: [dragon-rider-core](../../../../../../AGENTS.md). Project overview: [architecture/build guide](../../../../../../../AGENTS.md).

## Immediate subdirectories

| Child guide | Responsibility | Original files below |
| --- | --- | ---: |
| [audit/](audit/AGENTS.md) | Test package for audit event persistence, proxy publication, repository searches/statistics, and schema behavior in dragon-rider-core. | 9 |
| [cache/](cache/AGENTS.md) | Test package for cache lookup, invalidation, TTL behavior, provider contracts, and optional polling in dragon-rider-core. | 3 |
| [parser/](parser/AGENTS.md) | Test package for XML configuration validation, feature/property loading, parameters, and import/export in dragon-rider-core. | 3 |
| [property/](property/AGENTS.md) | Test package for typed property conversion, validation, fixed values, factories, multivalues, and property persistence in dragon-rider-core. | 10 |
| [security/](security/AGENTS.md) | Test package for authorization and permission handling in dragon-rider-core. | 1 |
| [store/](store/AGENTS.md) | Test package for feature/property store operations, shared adapter contracts, schema setup, and error handling in dragon-rider-core. | 9 |
| [strategy/](strategy/AGENTS.md) | Test package for built-in feature-strategy evaluation in dragon-rider-core. | 7 |
| [utils/](utils/AGENTS.md) | Test package for shared conversion, validation, I/O, and JDBC helpers in dragon-rider-core. | 8 |
| [web/](web/AGENTS.md) | Test package for web/API configuration in dragon-rider-core. | 2 |

## Direct files

| File | Responsibility and useful details |
| --- | --- |
| [AbstractDragonRiderTest.java](AbstractDragonRiderTest.java) | JUnit test class with 1 local @Test method. Declaration: `public abstract class AbstractDragonRiderTest implements TestConstantsDragonRider`. Methods: `testMock`, `initDragonRider`. 3 distinct public/protected method names in total. |
| [AssertDragonRider.java](AssertDragonRider.java) | Test fixture, example, or helper used by this module tests. Declaration: `public class AssertDragonRider`. Methods: `assertThatFeatureExist`, `assertThatPropertyExist`, `assertThatFeatureDoesNotExist`, `assertThatPropertyDoesNotExist`, `assertThatFeatureFlipped`, `assertThatFeatureNotFlipped`, `assertThatCurrentUserIsAllowedOnFeature`, `assertThatCurrentUserIsNotAllowedOnFeature`, `assertThatStoreHasSize`, `assertThatStoreHasNumberOfGroups`. 26 distinct public/protected method names in total. |
| [DefinedPermissionSecurityManager.java](DefinedPermissionSecurityManager.java) | Test fixture, example, or helper used by this module tests. Declaration: `public class DefinedPermissionSecurityManager extends AbstractAuthorizationManager`. Methods: `listAllPermissions`. 3 distinct public/protected method names in total. |
| [DragonRider_autocreate_multithreaded_Test.java](DragonRider_autocreate_multithreaded_Test.java) | JUnit test class with 3 local @Test methods. Declaration: `public class DragonRider_autocreate_multithreaded_Test extends AbstractDragonRiderTest`. Methods: `initDragonRider`, `autoCreateFeatureCheckTest`, `autoCreateFeatureEnableTest`, `autoCreateFeatureDisnableTest`, `create`. |
| [DragonRiderInitializationTest.java](DragonRiderInitializationTest.java) | JUnit test class with 3 local @Test methods. Declaration: `public class DragonRiderInitializationTest`. Methods: `testInitConstructor1`, `testInitConstructor2`, `testInitConstructor3`. |
| [DragonRiderTest.java](DragonRiderTest.java) | JUnit test class with 33 local @Test methods. Declaration: `public class DragonRiderTest extends AbstractDragonRiderTest`. Methods: `initDragonRider`, `readFeatureNotFound`, `testDeleteFeature`, `testDisableWithAudit`, `createDeleteProperty`, `monitoringAudit`, `enableDisableGroups`, `testReadCoreMetadata`, `testToString`, `helloWorldTest`. 34 distinct public/protected method names in total. |
| [FeatureTest.java](FeatureTest.java) | JUnit test class with 21 local @Test methods. Declaration: `public class FeatureTest`. Methods: `testFeatureNameNull`, `testFeatureNameEmpty`, `testDescriptionNull`, `testRolesEmpty`, `testFullToStringImpl`, `testBuildFromScratchFeature`, `testCopyConstructorFeature`, `testProperty`, `testPropertyNotFound`, `testFlipExecContext`. 21 distinct public/protected method names in total. |
| [TestConstantsDragonRider.java](TestConstantsDragonRider.java) | Test fixture, example, or helper used by this module tests. Declaration: `public interface TestConstantsDragonRider`. |

## Change guidance

- Reuse the module test setup and shared contract superclasses; inspect inherited tests as well as local @Test methods.
- Keep referenced XML, SQL, properties, or backend fixtures aligned with test initialization. Integration naming and lifecycle are described in the module/project guides.

## Related project types imported here

| Type | Local consumers |
| --- | --- |
| [DragonRider](../../../../../main/java/org/dragonrider/DragonRider.java) | `AbstractDragonRiderTest`, `AssertDragonRider`, `DragonRiderInitializationTest`, `DragonRiderTest`, `DragonRider_autocreate_multithreaded_Test` |
| [Event](../../../../../main/java/org/dragonrider/audit/Event.java) | `DragonRiderTest` |
| [EventConstants](../../../../../main/java/org/dragonrider/audit/EventConstants.java) | `DragonRiderTest` |
| [EventPublisher](../../../../../main/java/org/dragonrider/audit/EventPublisher.java) | `DragonRiderTest` |
| [PropertyStoreAuditProxy](../../../../../main/java/org/dragonrider/audit/proxy/PropertyStoreAuditProxy.java) | `DragonRiderTest` |
| [InMemoryEventRepository](../../../../../main/java/org/dragonrider/audit/repository/InMemoryEventRepository.java) | `DragonRiderTest` |
| [InMemoryCacheManager](../../../../../main/java/org/dragonrider/cache/InMemoryCacheManager.java) | `DragonRiderTest` |
| [Feature](../../../../../main/java/org/dragonrider/core/Feature.java) | `DragonRiderTest`, `DragonRider_autocreate_multithreaded_Test`, `FeatureTest` |
| [RelicVault](../../../../../main/java/org/dragonrider/core/RelicVault.java) | `AbstractDragonRiderTest` |
| [ToggleContext](../../../../../main/java/org/dragonrider/core/ToggleContext.java) | `AbstractDragonRiderTest`, `DragonRiderTest`, `FeatureTest` |
| [ToggleDoctrine](../../../../../main/java/org/dragonrider/core/ToggleDoctrine.java) | `AbstractDragonRiderTest` |
| [FeatureNotFoundException](../../../../../main/java/org/dragonrider/exception/FeatureNotFoundException.java) | `DragonRiderTest` |
| [PropertyNotFoundException](../../../../../main/java/org/dragonrider/exception/PropertyNotFoundException.java) | `FeatureTest` |
| [EstateScroll](../../../../../main/java/org/dragonrider/property/EstateScroll.java) | `DragonRiderTest`, `FeatureTest` |
| [Property](../../../../../main/java/org/dragonrider/property/Property.java) | `AssertDragonRider`, `DragonRiderTest` |
| [AbstractAuthorizationManager](../../../../../main/java/org/dragonrider/security/AbstractAuthorizationManager.java) | `DefinedPermissionSecurityManager` |
| [AuthorizationsManager](../../../../../main/java/org/dragonrider/security/AuthorizationsManager.java) | `AbstractDragonRiderTest`, `DragonRiderInitializationTest` |
| [InMemoryRelicVault](../../../../../main/java/org/dragonrider/store/InMemoryRelicVault.java) | `DragonRiderInitializationTest`, `DragonRiderTest`, `DragonRider_autocreate_multithreaded_Test` |

Additional local dependencies are visible in the Java import lists.
