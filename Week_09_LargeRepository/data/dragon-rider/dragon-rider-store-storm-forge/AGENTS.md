<!-- Hierarchical repository guide. Keep paths and responsibilities aligned with the source. -->
# Agent guide: dragon-rider/dragon-rider-store-storm-forge

Hazelcast cache manager and feature/property stores built on the JCache module.

Parent context: [../AGENTS.md](../AGENTS.md). Project overview: [architecture/build guide](../AGENTS.md).

## Module relationships

- Parent build: [project architecture and build guide](../AGENTS.md).
- Maven artifact: `org.dragon-rider:dragon-rider-store-storm-forge`; declared/inherited version `1.8.3`.
- Reactor membership: listed in the parent POM.

Hazelcast cache manager and feature/property stores built on the JCache module.

| Direct dependency | Scope | Local guide, when present |
| --- | --- | --- |
| `dragon-rider-store-rune-coffer` | compile | [dragon-rider-store-rune-coffer](../dragon-rider-store-rune-coffer/AGENTS.md) |
| `hazelcast` | compile | External artifact |
| `dragon-rider-test` | test | [dragon-rider-test](../dragon-rider-test/AGENTS.md) |
| `junit` | test | External artifact |
| `jcl-over-slf4j` | test | External artifact |
| `logback-classic` | test | External artifact |
| `jansi` | compile | External artifact |

## Implementation and test entry points

- [src/main/java/org/dragonrider/stormforge](src/main/java/org/dragonrider/stormforge/AGENTS.md): Backend connection, constants, mapping, or integration types. Hazelcast cache manager and feature/property stores built on the JCache module.
- [src/main/java/org/dragonrider/stormforge/store](src/main/java/org/dragonrider/stormforge/store/AGENTS.md): Persistence adapter implementations for this module. Hazelcast cache manager and feature/property stores built on the JCache module.

Test package guides: [src/test/java/org/dragonrider/stormforge](src/test/java/org/dragonrider/stormforge/AGENTS.md), [src/test/java/org/dragonrider/stormforge/store](src/test/java/org/dragonrider/stormforge/store/AGENTS.md).

Module-level build plugins: `maven-compiler-plugin`. Parent plugins are inherited as described in the project guide.

For code changes, inspect the existing module tests and backend fixtures first. From the project directory, the unit-test selection pattern is `mvn -pl dragon-rider-store-storm-forge -am test -Dmaven.test.skip=false -DskipITs=true`; use `verify` with `-DskipITs=false` only when the integration setup is ready. These commands are unverified in this environment; see the parent guide for source-header side effects and snapshot build limitations.

## Immediate subdirectories

| Child guide | Responsibility | Original files below |
| --- | --- | ---: |
| [src/](src/AGENTS.md) | Maven source layout for dragon-rider-store-storm-forge, separating production code/resources, test fixtures, and any local documentation/license assets. | 9 |

## Direct files

| File | Responsibility and useful details |
| --- | --- |
| [pom.xml](pom.xml) | Module Maven descriptor: coordinates, dependencies/scopes, and any build overrides. |
