<!-- Hierarchical repository guide. Keep paths and responsibilities aligned with the source. -->
# Agent guide: dragon-rider/dragon-rider-test/src/test/java/org/dragonrider/test/security

Test package for authorization and permission handling in dragon-rider-test.

Parent context: [../AGENTS.md](../AGENTS.md). Owning module: [dragon-rider-test](../../../../../../../AGENTS.md). Project overview: [architecture/build guide](../../../../../../../../AGENTS.md).

This is a leaf directory; there are no child directories in the inspected snapshot.

## Direct files

| File | Responsibility and useful details |
| --- | --- |
| [AssertTest.java](AssertTest.java) | JUnit test class with 7 local @Test methods. Declaration: `public class AssertTest`. Methods: `initDRAGONRIDER`, `testUserNotAllowed`, `testExistProperty`, `testUserAllowed`, `testAssertThatFeatureNotFlipped`, `testAssertThatFeatureDoesNotHaveProperties`, `testAssertThatFeatureNotInGroup`, `eventConstant`. |
| [DefaultAuthorisationTest.java](DefaultAuthorisationTest.java) | JUnit test class with 2 local @Test methods. Declaration: `public class DefaultAuthorisationTest`. Methods: `testDefaultSecurityManager`, `testDefaultSecurityManagerBis`. |

## Change guidance

- Reuse the module test setup and shared contract superclasses; inspect inherited tests as well as local @Test methods.
- Keep referenced XML, SQL, properties, or backend fixtures aligned with test initialization. Integration naming and lifecycle are described in the module/project guides.

## Related project types imported here

| Type | Local consumers |
| --- | --- |
| [DragonRider](../../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/DragonRider.java) | `AssertTest` |
| [InMemoryPropertyStore](../../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/property/store/InMemoryPropertyStore.java) | `AssertTest` |
| [InMemoryRelicVault](../../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/store/InMemoryRelicVault.java) | `AssertTest` |
| [Util](../../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/utils/Util.java) | `AssertTest`, `DefaultAuthorisationTest` |
| [AssertDragonRider](../../../../../../main/java/org/dragonrider/test/AssertDragonRider.java) | `AssertTest` |
| [TestsDragonRiderConstants](../../../../../../main/java/org/dragonrider/test/TestsDragonRiderConstants.java) | `AssertTest` |
