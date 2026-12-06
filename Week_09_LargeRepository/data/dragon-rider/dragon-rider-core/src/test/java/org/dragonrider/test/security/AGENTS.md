<!-- Hierarchical repository guide. Keep paths and responsibilities aligned with the source. -->
# Agent guide: dragon-rider/dragon-rider-core/src/test/java/org/dragonrider/test/security

Test package for authorization and permission handling in dragon-rider-core.

Parent context: [../AGENTS.md](../AGENTS.md). Owning module: [dragon-rider-core](../../../../../../../AGENTS.md). Project overview: [architecture/build guide](../../../../../../../../AGENTS.md).

This is a leaf directory; there are no child directories in the inspected snapshot.

## Direct files

| File | Responsibility and useful details |
| --- | --- |
| [AuthorizationManagementTest.java](AuthorizationManagementTest.java) | JUnit test class with 4 local @Test methods. Declaration: `public class AuthorizationManagementTest extends AbstractDragonRiderTest`. Methods: `initDragonRider`, `testAllowed`, `testNotAllowed`, `testAllowedNoManager`, `testToJson`. |

## Change guidance

- Reuse the module test setup and shared contract superclasses; inspect inherited tests as well as local @Test methods.
- Keep referenced XML, SQL, properties, or backend fixtures aligned with test initialization. Integration naming and lifecycle are described in the module/project guides.

## Related project types imported here

| Type | Local consumers |
| --- | --- |
| [DragonRider](../../../../../../main/java/org/dragonrider/DragonRider.java) | `AuthorizationManagementTest` |
| [Feature](../../../../../../main/java/org/dragonrider/core/Feature.java) | `AuthorizationManagementTest` |
| [AuthorizationsManager](../../../../../../main/java/org/dragonrider/security/AuthorizationsManager.java) | `AuthorizationManagementTest` |
| [AbstractDragonRiderTest](../AbstractDragonRiderTest.java) | `AuthorizationManagementTest` |
