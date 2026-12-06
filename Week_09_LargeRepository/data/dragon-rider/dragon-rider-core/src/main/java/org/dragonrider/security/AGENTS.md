<!-- Hierarchical repository guide. Keep paths and responsibilities aligned with the source. -->
# Agent guide: dragon-rider/dragon-rider-core/src/main/java/org/dragonrider/security

Authorization extension contract and shared serialization support; concrete Spring Security integration is a separate module.

Parent context: [../AGENTS.md](../AGENTS.md). Owning module: [dragon-rider-core](../../../../../../AGENTS.md). Project overview: [architecture/build guide](../../../../../../../AGENTS.md).

This is a leaf directory; there are no child directories in the inspected snapshot.

## Direct files

| File | Responsibility and useful details |
| --- | --- |
| [AbstractAuthorizationManager.java](AbstractAuthorizationManager.java) | Base authorization manager providing common JSON/string representation support. Methods: `toJson`. 2 distinct public/protected method names in total. |
| [AuthorizationsManager.java](AuthorizationsManager.java) | Extension contract for current user identity, current permissions, and available permissions. |
| [package-info.java](package-info.java) | Package declaration/documentation; no executable class is declared. |

## Change guidance

- Follow the existing module extension contracts and reuse its helpers/configuration. Related project types imported here are linked below.
