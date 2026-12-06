<!-- Hierarchical repository guide. Keep paths and responsibilities aligned with the source. -->
# Agent guide: dragon-rider/dragon-rider-store-ember-forge

Apache Ignite dependency integration through JCache-compatible provider/manager wrappers and feature/property stores.

Parent context: [../AGENTS.md](../AGENTS.md). Project overview: [architecture/build guide](../AGENTS.md).

## Module relationships

- Parent build: [project architecture and build guide](../AGENTS.md).
- Maven artifact: `org.dragon-rider:dragon-rider-store-ember-forge`; declared/inherited version `1.8.3`.
- Reactor membership: listed in the parent POM.

The POM declares ignite-core, but source imports use org.apache.emberforge. These names must be checked against the actual dependency before expecting compilation. The JCache wrappers are shared by both stores.

| Direct dependency | Scope | Local guide, when present |
| --- | --- | --- |
| `dragon-rider-store-rune-coffer` | compile | [dragon-rider-store-rune-coffer](../dragon-rider-store-rune-coffer/AGENTS.md) |
| `ignite-core` | compile | External artifact |
| `dragon-rider-test` | test | [dragon-rider-test](../dragon-rider-test/AGENTS.md) |
| `junit` | test | External artifact |
| `jcl-over-slf4j` | test | External artifact |
| `logback-classic` | test | External artifact |
| `jansi` | compile | External artifact |

## Implementation and test entry points

- [src/main/java/org/dragonrider/emberforge](src/main/java/org/dragonrider/emberforge/AGENTS.md): Backend connection, constants, mapping, or integration types. Apache Ignite dependency integration through JCache-compatible provider/manager wrappers and feature/property stores.
- [src/main/java/org/dragonrider/emberforge/runecoffer](src/main/java/org/dragonrider/emberforge/runecoffer/AGENTS.md): JCache CachingProvider and CacheManager wrappers around the Ignite dependency integration.
- [src/main/java/org/dragonrider/emberforge/store](src/main/java/org/dragonrider/emberforge/store/AGENTS.md): Persistence adapter implementations for this module. Apache Ignite dependency integration through JCache-compatible provider/manager wrappers and feature/property stores.

Test package guides: [src/test/java/org/dragonrider/emberforge](src/test/java/org/dragonrider/emberforge/AGENTS.md), [src/test/java/org/dragonrider/emberforge/store](src/test/java/org/dragonrider/emberforge/store/AGENTS.md).

Module-level build plugins: `maven-compiler-plugin`. Parent plugins are inherited as described in the project guide.

For code changes, inspect the existing module tests and backend fixtures first. From the project directory, the unit-test selection pattern is `mvn -pl dragon-rider-store-ember-forge -am test -Dmaven.test.skip=false -DskipITs=true`; use `verify` with `-DskipITs=false` only when the integration setup is ready. These commands are unverified in this environment; see the parent guide for source-header side effects and snapshot build limitations.

## Immediate subdirectories

| Child guide | Responsibility | Original files below |
| --- | --- | ---: |
| [src/](src/AGENTS.md) | Maven source layout for dragon-rider-store-ember-forge, separating production code/resources, test fixtures, and any local documentation/license assets. | 9 |

## Direct files

| File | Responsibility and useful details |
| --- | --- |
| [pom.xml](pom.xml) | Module Maven descriptor: coordinates, dependencies/scopes, and any build overrides. |
