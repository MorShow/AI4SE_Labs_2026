<!-- Hierarchical repository guide. Keep paths and responsibilities aligned with the source. -->
# Agent guide: dragon-rider/dragon-rider-webapi-gryphon-codex/src/main/java/org/dragonrider/web/api/security

Jersey request authentication/authorization filters that use shared ApiConfig and security contexts.

Parent context: [../AGENTS.md](../AGENTS.md). Owning module: [dragon-rider-webapi-gryphon-codex](../../../../../../../../AGENTS.md). Project overview: [architecture/build guide](../../../../../../../../../AGENTS.md).

This is a leaf directory; there are no child directories in the inspected snapshot.

## Direct files

| File | Responsibility and useful details |
| --- | --- |
| [DragonRiderAuthenticationFilter.java](DragonRiderAuthenticationFilter.java) | Request/application integration component. Declaration: `public class DragonRiderAuthenticationFilter implements ContainerRequestFilter`. Methods: `filter`. 3 distinct public/protected method names in total. |
| [DragonRiderAuthorizationFilter.java](DragonRiderAuthorizationFilter.java) | Request/application integration component. Declaration: `public class DragonRiderAuthorizationFilter implements ContainerRequestFilter`. Methods: `filter`. 5 distinct public/protected method names in total. |

## Change guidance

- Keep endpoint paths, request/response representations, status codes, security context, and consuming HTTP stores aligned with the Jersey integration tests.

## Related project types imported here

| Type | Local consumers |
| --- | --- |
| [ApiConfig](../../../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/web/ApiConfig.java) | `DragonRiderAuthenticationFilter`, `DragonRiderAuthorizationFilter` |
