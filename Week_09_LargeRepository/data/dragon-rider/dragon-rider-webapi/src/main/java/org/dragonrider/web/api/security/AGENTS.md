<!-- Hierarchical repository guide. Keep paths and responsibilities aligned with the source. -->
# Agent guide: dragon-rider/dragon-rider-webapi/src/main/java/org/dragonrider/web/api/security

JAX-RS security context implementation and its thread-local holder.

Parent context: [../AGENTS.md](../AGENTS.md). Owning module: [dragon-rider-webapi](../../../../../../../../AGENTS.md). Project overview: [architecture/build guide](../../../../../../../../../AGENTS.md).

This is a leaf directory; there are no child directories in the inspected snapshot.

## Direct files

| File | Responsibility and useful details |
| --- | --- |
| [DragonRiderSecurityContext.java](DragonRiderSecurityContext.java) | JAX-RS SecurityContext holding the current user name and roles. Methods: `getUserPrincipal`, `getName`, `isUserInRole`, `isSecure`, `getAuthenticationScheme`, `getUserRoles`, `setUserRoles`, `getUserName`. |
| [DRAGONRIDERSecurityContextHolder.java](DRAGONRIDERSecurityContextHolder.java) | Stores and retrieves the REST security context per thread. Methods: `save`. 2 distinct public/protected method names in total. |
| [package-info.java](package-info.java) | Package declaration/documentation; no executable class is declared. |

## Change guidance

- Keep endpoint paths, request/response representations, status codes, security context, and consuming HTTP stores aligned with the Jersey integration tests.
