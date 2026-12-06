<!-- Hierarchical repository guide. Keep paths and responsibilities aligned with the source. -->
# Agent guide: dragon-rider/dragon-rider-herald-hall/src/main/java/org/dragonrider/heraldhall/ansi

ANSI terminal escape sequences and enums for foreground/background colors and text attributes.

Parent context: [../AGENTS.md](../AGENTS.md). Owning module: [dragon-rider-herald-hall](../../../../../../../AGENTS.md). Project overview: [architecture/build guide](../../../../../../../../AGENTS.md).

This is a leaf directory; there are no child directories in the inspected snapshot.

## Direct files

| File | Responsibility and useful details |
| --- | --- |
| [AnsiBackGroundColor.java](AnsiBackGroundColor.java) | ANSI background-color escape values. Methods: `getCode`. |
| [AnsiConstants.java](AnsiConstants.java) | Shared names, keys, schema fields, or configuration constants for this integration. |
| [AnsiForegroundColor.java](AnsiForegroundColor.java) | ANSI foreground-color escape values. Methods: `getCode`. |
| [AnsiTerminal.java](AnsiTerminal.java) | Terminal output helper for ANSI text attributes, colors, cursor/control behavior. Methods: `foreGroundColor`, `textAttribute`, `print`, `white`, `yellow`, `red`, `cyan`, `green`, `logWarn`, `logInfo`. 12 distinct public/protected method names in total. |
| [AnsiTextAttribute.java](AnsiTextAttribute.java) | ANSI text-formatting attribute values. Methods: `getCode`. |
| [package-info.java](package-info.java) | Package declaration/documentation; no executable class is declared. |

## Change guidance

- Follow the existing module extension contracts and reuse its helpers/configuration. Related project types imported here are linked below.

## Related project types imported here

| Type | Local consumers |
| --- | --- |
| [OSSupported](../util/OSSupported.java) | `AnsiTerminal` |
| [OSUtil](../util/OSUtil.java) | `AnsiTerminal` |

## Related test entry points

- [dragon-rider/dragon-rider-herald-hall/src/test/java/org/dragonrider/heraldhall/AnsiTerminalTest.java](../../../../../../test/java/org/dragonrider/heraldhall/AnsiTerminalTest.java).
