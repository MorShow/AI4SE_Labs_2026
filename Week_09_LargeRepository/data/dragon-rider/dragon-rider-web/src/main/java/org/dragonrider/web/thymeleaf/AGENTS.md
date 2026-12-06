<!-- Hierarchical repository guide. Keep paths and responsibilities aligned with the source. -->
# Agent guide: dragon-rider/dragon-rider-web/src/main/java/org/dragonrider/web/thymeleaf

Thymeleaf dialect, enable/disable attribute processors, and localization resolver.

Parent context: [../AGENTS.md](../AGENTS.md). Owning module: [dragon-rider-web](../../../../../../../AGENTS.md). Project overview: [architecture/build guide](../../../../../../../../AGENTS.md).

This is a leaf directory; there are no child directories in the inspected snapshot.

## Direct files

| File | Responsibility and useful details |
| --- | --- |
| [CustomMessageResolver.java](CustomMessageResolver.java) | Resolves localized console messages from the packaged resource bundles. Methods: `initialize`, `resolveMessage`, `createAbsentMessageRepresentation`. 5 distinct public/protected method names in total. Empty or null-only bodies include `catch`; inspect whether they are intentional no-ops or unfinished operations. |
| [DRAGONRIDERDialect.java](DRAGONRIDERDialect.java) | Thymeleaf dialect registering feature enable/disable attribute processors. |
| [DragonRiderDisableAttrProcessor.java](DragonRiderDisableAttrProcessor.java) | Thymeleaf conditional visibility processor for disabled features. Methods: `isVisible`. |
| [DragonRiderEnableAttrProcessor.java](DragonRiderEnableAttrProcessor.java) | Thymeleaf conditional visibility processor for enabled features. Methods: `isVisible`. |

## Change guidance

- Follow the existing module extension contracts and reuse its helpers/configuration. Related project types imported here are linked below.

## Related project types imported here

| Type | Local consumers |
| --- | --- |
| [DragonRider](../../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/DragonRider.java) | `DragonRiderDisableAttrProcessor`, `DragonRiderEnableAttrProcessor` |
| [WebConstants](../bean/WebConstants.java) | `CustomMessageResolver` |
