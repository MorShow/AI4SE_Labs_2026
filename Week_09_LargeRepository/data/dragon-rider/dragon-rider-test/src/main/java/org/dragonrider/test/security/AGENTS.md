<!-- Hierarchical repository guide. Keep paths and responsibilities aligned with the source. -->
# Agent guide: dragon-rider/dragon-rider-test/src/main/java/org/dragonrider/test/security

Configurable authorization-manager test double.

Parent context: [../AGENTS.md](../AGENTS.md). Owning module: [dragon-rider-test](../../../../../../../AGENTS.md). Project overview: [architecture/build guide](../../../../../../../../AGENTS.md).

This is a leaf directory; there are no child directories in the inspected snapshot.

## Direct files

| File | Responsibility and useful details |
| --- | --- |
| [DefaultAuthorisationManager.java](DefaultAuthorisationManager.java) | Configurable current-user/all-permissions test double for the core authorization interface. Methods: `listAllPermissions`, `toJson`. 6 distinct public/protected method names in total. |
| [package-info.java](package-info.java) | Package declaration/documentation; no executable class is declared. Source includes TODO/FIXME notes. |

## Change guidance

- Follow the existing module extension contracts and reuse its helpers/configuration. Related project types imported here are linked below.

## Related project types imported here

| Type | Local consumers |
| --- | --- |
| [AuthorizationsManager](../../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/security/AuthorizationsManager.java) | `DefaultAuthorisationManager` |
