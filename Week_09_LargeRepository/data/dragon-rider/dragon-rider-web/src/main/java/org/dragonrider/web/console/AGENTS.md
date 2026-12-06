<!-- Hierarchical repository guide. Keep paths and responsibilities aligned with the source. -->
# Agent guide: dragon-rider/dragon-rider-web/src/main/java/org/dragonrider/web/console

Console message resolution and image-to-base64 caching for template rendering.

Parent context: [../AGENTS.md](../AGENTS.md). Owning module: [dragon-rider-web](../../../../../../../AGENTS.md). Project overview: [architecture/build guide](../../../../../../../../AGENTS.md).

This is a leaf directory; there are no child directories in the inspected snapshot.

## Direct files

| File | Responsibility and useful details |
| --- | --- |
| [CustomMessageResolver.java](CustomMessageResolver.java) | Resolves localized console messages from the packaged resource bundles. Methods: `initialize`, `resolveMessage`, `createAbsentMessageRepresentation`. 5 distinct public/protected method names in total. |
| [ImageProvider.java](ImageProvider.java) | Loads images as base64 and caches them for console template contexts. Methods: `addImageToContext`. 2 distinct public/protected method names in total. Empty or null-only bodies include `catch`; inspect whether they are intentional no-ops or unfinished operations. |

## Change guidance

- Follow the existing module extension contracts and reuse its helpers/configuration. Related project types imported here are linked below.
