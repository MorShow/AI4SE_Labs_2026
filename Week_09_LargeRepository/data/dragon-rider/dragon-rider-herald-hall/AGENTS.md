<!-- Hierarchical repository guide. Keep paths and responsibilities aligned with the source. -->
# Agent guide: dragon-rider/dragon-rider-herald-hall

Interactive command-line shell with Apache Commons CLI parsing, ANSI output, connection configuration, and feature administration.

Parent context: [../AGENTS.md](../AGENTS.md). Project overview: [architecture/build guide](../AGENTS.md).

## Module relationships

- Parent build: [project architecture and build guide](../AGENTS.md).
- Maven artifact: `org.dragon-rider:dragon-rider-herald-hall`; declared/inherited version `1.8.3`.
- Reactor membership: listed in the parent POM.

MainHeraldHall is the entry point; DragonRiderHeraldHallProcessor handles commands. The README suggests exec:java, but the local POM does not configure an exec plugin or mainClass. Inspect and supply launch settings before using that example.

| Direct dependency | Scope | Local guide, when present |
| --- | --- | --- |
| `jansi` | compile | External artifact |
| `jcl-over-slf4j` | compile | External artifact |
| `logback-classic` | compile | External artifact |
| `junit` | test | External artifact |
| `dragon-rider-rune-ward` | compile | [dragon-rider-rune-ward](../dragon-rider-rune-ward/AGENTS.md) |
| `dragon-rider-store-rune-coffer` | compile | [dragon-rider-store-rune-coffer](../dragon-rider-store-rune-coffer/AGENTS.md) |
| `commons-cli` | compile | External artifact |
| `commons-lang` | compile | External artifact |

## Implementation and test entry points

- [src/main/java/org/dragonrider/heraldhall](src/main/java/org/dragonrider/heraldhall/AGENTS.md): MainHeraldHall entry point, interactive command processor, CLI options, and terminal display formatting.
- [src/main/java/org/dragonrider/heraldhall/ansi](src/main/java/org/dragonrider/heraldhall/ansi/AGENTS.md): ANSI terminal escape sequences and enums for foreground/background colors and text attributes.
- [src/main/java/org/dragonrider/heraldhall/util](src/main/java/org/dragonrider/heraldhall/util/AGENTS.md): Operating-system classification helpers for console behavior.

Test package guides: [src/test/java/org/dragonrider/heraldhall](src/test/java/org/dragonrider/heraldhall/AGENTS.md).

For code changes, inspect the existing module tests and backend fixtures first. From the project directory, the unit-test selection pattern is `mvn -pl dragon-rider-herald-hall -am test -Dmaven.test.skip=false -DskipITs=true`; use `verify` with `-DskipITs=false` only when the integration setup is ready. These commands are unverified in this environment; see the parent guide for source-header side effects and snapshot build limitations.

## Immediate subdirectories

| Child guide | Responsibility | Original files below |
| --- | --- | ---: |
| [src/](src/AGENTS.md) | Maven source layout for dragon-rider-herald-hall, separating production code/resources, test fixtures, and any local documentation/license assets. | 24 |

## Direct files

| File | Responsibility and useful details |
| --- | --- |
| [pom.xml](pom.xml) | Module Maven descriptor: coordinates, dependencies/scopes, and any build overrides. |
| [README.md](README.md) | Existing module usage/examples; cross-check against local implementation and POM because some examples use transformed names or old versions. |
