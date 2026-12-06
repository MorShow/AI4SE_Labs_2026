<!-- Hierarchical repository guide. Keep paths and responsibilities aligned with the source. -->
# Agent guide: dragon-rider/dragon-rider-webapi-gryphon-codex/src/test/java/org/dragonrider/web/api/test/filter

Test package for API-key and authorization request filtering in dragon-rider-webapi-gryphon-codex.

Parent context: [../AGENTS.md](../AGENTS.md). Owning module: [dragon-rider-webapi-gryphon-codex](../../../../../../../../../AGENTS.md). Project overview: [architecture/build guide](../../../../../../../../../../AGENTS.md).

This is a leaf directory; there are no child directories in the inspected snapshot.

## Direct files

| File | Responsibility and useful details |
| --- | --- |
| [ApiKeyValidatorFilterTest.java](ApiKeyValidatorFilterTest.java) | JUnit test class with 6 local @Test methods. Declaration: `public class ApiKeyValidatorFilterTest`. Methods: `testApiKeyValidaton`, `testFilterNondeader`, `testFilterInvalid`, `testFilterApiKeyNotFound`, `testFilterApiKeyExpired`, `testFilterOK`. |
| [MockResourceClass.java](MockResourceClass.java) | Test fixture, example, or helper used by this module tests. Declaration: `public class MockResourceClass< T >`. Methods: `denyAll`, `permitAll`, `user`, `nothing`. |
| [SecurityAuthorizationFilterTest.java](SecurityAuthorizationFilterTest.java) | JUnit test class with 6 local @Test methods. Declaration: `public class SecurityAuthorizationFilterTest`. Methods: `initResources`, `testDenyAll`, `testPermitAll`, `testRoleAllowed`, `testRoleNothing`, `testRoleAllowedInvalid`, `testAccessors`. 9 distinct public/protected method names in total. |

## Change guidance

- Reuse the module test setup and shared contract superclasses; inspect inherited tests as well as local @Test methods.
- Keep referenced XML, SQL, properties, or backend fixtures aligned with test initialization. Integration naming and lifecycle are described in the module/project guides.

## Related project types imported here

| Type | Local consumers |
| --- | --- |
| [Util](../../../../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/utils/Util.java) | `SecurityAuthorizationFilterTest` |
| [ApiConfig](../../../../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/web/ApiConfig.java) | `SecurityAuthorizationFilterTest` |
| [ApiKey](../../../../../../../../main/java/org/dragonrider/web/api/filter/ApiKey.java) | `ApiKeyValidatorFilterTest` |
| [ApiKeyValidatorFilter](../../../../../../../../main/java/org/dragonrider/web/api/filter/ApiKeyValidatorFilter.java) | `ApiKeyValidatorFilterTest` |
| [DragonRiderAuthorizationFilter](../../../../../../../../main/java/org/dragonrider/web/api/security/DragonRiderAuthorizationFilter.java) | `SecurityAuthorizationFilterTest` |
| [DragonRiderSecurityContext](../../../../../../../../../../dragon-rider-webapi/src/main/java/org/dragonrider/web/api/security/DragonRiderSecurityContext.java) | `SecurityAuthorizationFilterTest` |
