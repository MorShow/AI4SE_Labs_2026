<!-- Hierarchical repository guide. Keep paths and responsibilities aligned with the source. -->
# Agent guide: dragon-rider/dragon-rider-herald-hall/src/main/java/org/dragonrider/heraldhall

MainHeraldHall entry point, interactive command processor, CLI options, and terminal display formatting.

Parent context: [../AGENTS.md](../AGENTS.md). Owning module: [dragon-rider-herald-hall](../../../../../../AGENTS.md). Project overview: [architecture/build guide](../../../../../../../AGENTS.md).

## Immediate subdirectories

| Child guide | Responsibility | Original files below |
| --- | --- | ---: |
| [ansi/](ansi/AGENTS.md) | ANSI terminal escape sequences and enums for foreground/background colors and text attributes. | 6 |
| [util/](util/AGENTS.md) | Operating-system classification helpers for console behavior. | 3 |

## Direct files

| File | Responsibility and useful details |
| --- | --- |
| [DragonRiderHeraldHallDisplay.java](DragonRiderHeraldHallDisplay.java) | Formats shell output and help/display components. Methods: `displayBanner`, `displayPrompt`, `displayHelpNotConnected`, `displayHelpConnected`, `displayEnvironments`, `displayConf`, `displayProperties`, `displayFeatures`. |
| [DragonRiderHeraldHallOptions.java](DragonRiderHeraldHallOptions.java) | Defines the command-line options accepted by the shell. Methods: `connectOptions`, `enableFeatureOptions`, `enableGroupOptions`, `grantOptions`, `addGroupOptions`, `propertyOptions`. |
| [DragonRiderHeraldHallProcessor.java](DragonRiderHeraldHallProcessor.java) | Parses and executes interactive shell commands and manages connection state. Methods: `evaluate`, `parseSpringContext`. 4 distinct public/protected method names in total. |
| [MainHeraldHall.java](MainHeraldHall.java) | Command-line application entry point. Methods: `main`. Source includes TODO/FIXME notes. |
| [package-info.java](package-info.java) | Package declaration/documentation; no executable class is declared. |

## Change guidance

- Follow the existing module extension contracts and reuse its helpers/configuration. Related project types imported here are linked below.

## Related project types imported here

| Type | Local consumers |
| --- | --- |
| [DragonRider](../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/DragonRider.java) | `DragonRiderHeraldHallDisplay`, `DragonRiderHeraldHallProcessor` |
| [Feature](../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/core/Feature.java) | `DragonRiderHeraldHallDisplay` |
| [RelicVault](../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/core/RelicVault.java) | `DragonRiderHeraldHallDisplay` |
| [EstateScroll](../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/property/EstateScroll.java) | `DragonRiderHeraldHallDisplay` |
| [Property](../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/property/Property.java) | `DragonRiderHeraldHallDisplay` |
| [PropertyBigDecimal](../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/property/PropertyBigDecimal.java) | `DragonRiderHeraldHallDisplay` |
| [PropertyBigInteger](../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/property/PropertyBigInteger.java) | `DragonRiderHeraldHallDisplay` |
| [PropertyBoolean](../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/property/PropertyBoolean.java) | `DragonRiderHeraldHallDisplay` |
| [PropertyByte](../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/property/PropertyByte.java) | `DragonRiderHeraldHallDisplay` |
| [PropertyDouble](../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/property/PropertyDouble.java) | `DragonRiderHeraldHallDisplay` |
| [PropertyFloat](../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/property/PropertyFloat.java) | `DragonRiderHeraldHallDisplay` |
| [PropertyInt](../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/property/PropertyInt.java) | `DragonRiderHeraldHallDisplay` |
| [PropertyLogLevel](../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/property/PropertyLogLevel.java) | `DragonRiderHeraldHallDisplay` |
| [PropertyLong](../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/property/PropertyLong.java) | `DragonRiderHeraldHallDisplay` |
| [PropertyShort](../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/property/PropertyShort.java) | `DragonRiderHeraldHallDisplay` |
| [PropertyStore](../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/property/store/PropertyStore.java) | `DragonRiderHeraldHallDisplay` |
| [Util](../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/utils/Util.java) | `DragonRiderHeraldHallDisplay` |
| [AnsiForegroundColor](ansi/AnsiForegroundColor.java) | `DragonRiderHeraldHallDisplay`, `DragonRiderHeraldHallProcessor` |

Additional local dependencies are visible in the Java import lists.
