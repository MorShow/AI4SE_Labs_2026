<!-- Hierarchical repository guide. Keep paths and responsibilities aligned with the source. -->
# Agent guide: dragon-rider/dragon-rider-security-spring/src/test/java/org/dragonrider/security/test

Test package and support fixtures for authorization adapter that obtains the current user and granted permissions from Spring Security.

Parent context: [../AGENTS.md](../AGENTS.md). Owning module: [dragon-rider-security-spring](../../../../../../../AGENTS.md). Project overview: [architecture/build guide](../../../../../../../../AGENTS.md).

This is a leaf directory; there are no child directories in the inspected snapshot.

## Direct files

| File | Responsibility and useful details |
| --- | --- |
| [FlipSecurityTests.java](FlipSecurityTests.java) | JUnit test class with 1 local @Test method. Declaration: `public class FlipSecurityTests`. Methods: `tearDown`, `testIsAuthenticatedAndAuthorized`. 3 distinct public/protected method names in total. |
| [FlipSecurityTests2.java](FlipSecurityTests2.java) | JUnit test class with 1 local @Test method. Declaration: `public class FlipSecurityTests2`. Methods: `tearDown`, `testIsAuthenticatedAndAuthorized`. 3 distinct public/protected method names in total. |

## Change guidance

- Reuse the module test setup and shared contract superclasses; inspect inherited tests as well as local @Test methods.
- Keep referenced XML, SQL, properties, or backend fixtures aligned with test initialization. Integration naming and lifecycle are described in the module/project guides.

## Related project types imported here

| Type | Local consumers |
| --- | --- |
| [DragonRider](../../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/DragonRider.java) | `FlipSecurityTests`, `FlipSecurityTests2` |
| [SpringSecurityAuthorisationManager](../../../../../../main/java/org/dragonrider/security/SpringSecurityAuthorisationManager.java) | `FlipSecurityTests`, `FlipSecurityTests2` |
