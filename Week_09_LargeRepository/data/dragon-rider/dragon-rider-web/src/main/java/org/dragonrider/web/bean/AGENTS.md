<!-- Hierarchical repository guide. Keep paths and responsibilities aligned with the source. -->
# Agent guide: dragon-rider/dragon-rider-web/src/main/java/org/dragonrider/web/bean

Console view models for runtime/store statistics and time intervals, plus web constants.

Parent context: [../AGENTS.md](../AGENTS.md). Owning module: [dragon-rider-web](../../../../../../../AGENTS.md). Project overview: [architecture/build guide](../../../../../../../../AGENTS.md).

This is a leaf directory; there are no child directories in the inspected snapshot.

## Direct files

| File | Responsibility and useful details |
| --- | --- |
| [HomeBean.java](HomeBean.java) | Console home-page view model containing runtime and store statistics. Methods: `getSecurity`, `getMonitoring`, `getVersion`, `getUptime`, `setUptime`, `getNbFeature`, `getNbGroup`, `getNbEvents`, `getRelicVault`, `getPropertyStore`. 12 distinct public/protected method names in total. |
| [Interval.java](Interval.java) | Start/end time interval used by console monitoring queries. Methods: `getStartTime`, `setStartTime`, `getEndTime`, `setEndTime`. |
| [WebConstants.java](WebConstants.java) | Shared names, keys, schema fields, or configuration constants for this integration. |

## Change guidance

- Follow the existing module extension contracts and reuse its helpers/configuration. Related project types imported here are linked below.

## Related project types imported here

| Type | Local consumers |
| --- | --- |
| [DragonRider](../../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/DragonRider.java) | `HomeBean` |
| [EventRepository](../../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/audit/repository/EventRepository.java) | `HomeBean` |
| [DragonRiderCacheProxy](../../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/cache/DragonRiderCacheProxy.java) | `HomeBean` |
| [RelicVault](../../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/core/RelicVault.java) | `HomeBean` |
| [PropertyStore](../../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/property/store/PropertyStore.java) | `HomeBean` |
| [AuthorizationsManager](../../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/security/AuthorizationsManager.java) | `HomeBean` |
