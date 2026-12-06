<!-- Hierarchical repository guide. Keep paths and responsibilities aligned with the source. -->
# Agent guide: dragon-rider/dragon-rider-store-raven-roost/src/main/java/org/dragonrider/ravenroost

Backend connection, constants, mapping, or integration types. Ehcache dependency integration for caching and feature/property stores, plus an unfinished event adapter and Terracotta test configuration.

Parent context: [../AGENTS.md](../AGENTS.md). Owning module: [dragon-rider-store-raven-roost](../../../../../../AGENTS.md). Project overview: [architecture/build guide](../../../../../../../AGENTS.md).

This is a leaf directory; there are no child directories in the inspected snapshot.

## Direct files

| File | Responsibility and useful details |
| --- | --- |
| [DRAGONRIDERRavenRoostConstants.java](DRAGONRIDERRavenRoostConstants.java) | Shared names, keys, schema fields, or configuration constants for this integration. |
| [DragonRiderRavenRoostWrapper.java](DragonRiderRavenRoostWrapper.java) | Shared access to configured backend cache instances. Methods: `getCacheProperties`, `getCacheFeatures`. |
| [package-info.java](package-info.java) | Package declaration/documentation; no executable class is declared. |

## Change guidance

- Follow the existing module extension contracts and reuse its helpers/configuration. Related project types imported here are linked below.
