<!-- Hierarchical repository guide. Keep paths and responsibilities aligned with the source. -->
# Agent guide: dragon-rider/dragon-rider-herald-hall/src/main/java/org/dragonrider/heraldhall/util

Operating-system classification helpers for console behavior.

Parent context: [../AGENTS.md](../AGENTS.md). Owning module: [dragon-rider-herald-hall](../../../../../../../AGENTS.md). Project overview: [architecture/build guide](../../../../../../../../AGENTS.md).

This is a leaf directory; there are no child directories in the inspected snapshot.

## Direct files

| File | Responsibility and useful details |
| --- | --- |
| [OSSupported.java](OSSupported.java) | Supported operating-system categories for shell behavior. Methods: `getName`. |
| [OSUtil.java](OSUtil.java) | Detects/classifies the current operating system. Methods: `getCurrentOS`. |
| [package-info.java](package-info.java) | Package declaration/documentation; no executable class is declared. |

## Change guidance

- Follow the existing module extension contracts and reuse its helpers/configuration. Related project types imported here are linked below.
