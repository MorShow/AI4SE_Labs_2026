<!-- Hierarchical repository guide. Keep paths and responsibilities aligned with the source. -->
# Agent guide: dragon-rider/dragon-rider-store-guild-charter

Apache Commons Configuration bridge: expose configuration as a property store or a property store as Configuration.

Parent context: [../AGENTS.md](../AGENTS.md). Project overview: [architecture/build guide](../AGENTS.md).

## Module relationships

- Parent build: [project architecture and build guide](../AGENTS.md).
- Maven artifact: `org.dragon-rider:dragon-rider-store-guild-charter`; declared/inherited version `1.8.3`.
- Reactor membership: listed in the parent POM.

This module supplies properties and a Commons Configuration bridge, not a feature or audit store.

| Direct dependency | Scope | Local guide, when present |
| --- | --- | --- |
| `dragon-rider-core` | compile | [dragon-rider-core](../dragon-rider-core/AGENTS.md) |
| `commons-configuration` | compile | External artifact |
| `junit` | test | External artifact |
| `dragon-rider-test` | test | [dragon-rider-test](../dragon-rider-test/AGENTS.md) |
| `jcl-over-slf4j` | test | External artifact |
| `logback-classic` | test | External artifact |
| `spring-test` | test | External artifact |

## Implementation and test entry points

- [src/main/java/org/dragonrider/commonsconf](src/main/java/org/dragonrider/commonsconf/AGENTS.md): Backend connection, constants, mapping, or integration types. Apache Commons Configuration bridge: expose configuration as a property store or a property store as Configuration.

Test package guides: [src/test/java/org/dragonrider/commonsconf](src/test/java/org/dragonrider/commonsconf/AGENTS.md).

For code changes, inspect the existing module tests and backend fixtures first. From the project directory, the unit-test selection pattern is `mvn -pl dragon-rider-store-guild-charter -am test -Dmaven.test.skip=false -DskipITs=true`; use `verify` with `-DskipITs=false` only when the integration setup is ready. These commands are unverified in this environment; see the parent guide for source-header side effects and snapshot build limitations.

## Immediate subdirectories

| Child guide | Responsibility | Original files below |
| --- | --- | ---: |
| [src/](src/AGENTS.md) | Maven source layout for dragon-rider-store-guild-charter, separating production code/resources, test fixtures, and any local documentation/license assets. | 8 |

## Direct files

| File | Responsibility and useful details |
| --- | --- |
| [pom.xml](pom.xml) | Module Maven descriptor: coordinates, dependencies/scopes, and any build overrides. |
