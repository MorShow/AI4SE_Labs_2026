<!-- Hierarchical repository guide. Keep paths and responsibilities aligned with the source. -->
# Agent guide: dragon-rider/dragon-rider-security-spring/src/main/java/org/dragonrider/security

SpringSecurityAuthorisationManager adapts SecurityContextHolder authentication/authorities to core authorization.

Parent context: [../AGENTS.md](../AGENTS.md). Owning module: [dragon-rider-security-spring](../../../../../../AGENTS.md). Project overview: [architecture/build guide](../../../../../../../AGENTS.md).

This is a leaf directory; there are no child directories in the inspected snapshot.

## Direct files

| File | Responsibility and useful details |
| --- | --- |
| [package-info.java](package-info.java) | Package declaration/documentation; no executable class is declared. |
| [SpringSecurityAuthorisationManager.java](SpringSecurityAuthorisationManager.java) | Reads Spring Security authentication and authorities for the core authorization interface. Methods: `listAllPermissions`. 3 distinct public/protected method names in total. |

## Change guidance

- Follow the existing module extension contracts and reuse its helpers/configuration. Related project types imported here are linked below.
