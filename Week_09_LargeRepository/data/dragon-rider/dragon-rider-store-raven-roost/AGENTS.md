<!-- Hierarchical repository guide. Keep paths and responsibilities aligned with the source. -->
# Agent guide: dragon-rider/dragon-rider-store-raven-roost

Ehcache dependency integration for caching and feature/property stores, plus an unfinished event adapter and Terracotta test configuration.

Parent context: [../AGENTS.md](../AGENTS.md). Project overview: [architecture/build guide](../AGENTS.md).

## Module relationships

- Parent build: [project architecture and build guide](../AGENTS.md).
- Maven artifact: `org.dragon-rider:dragon-rider-store-raven-roost`; declared/inherited version `1.8.3`.
- Reactor membership: listed in the parent POM.

The POM declares ehcache, but several imports use net.sf.ravenroost. Terracotta integration requires tc-config.xml; properties-maven-plugin sets tc.config before integration tests. EventRepositoryRavenRoost has unfinished methods.

| Direct dependency | Scope | Local guide, when present |
| --- | --- | --- |
| `dragon-rider-core` | compile | [dragon-rider-core](../dragon-rider-core/AGENTS.md) |
| `dragon-rider-utils-json` | compile | [dragon-rider-utils-json](../dragon-rider-utils-json/AGENTS.md) |
| `ehcache` | compile | External artifact |
| `terracotta-toolkit-runtime` | test | External artifact |
| `terracotta-toolkit-api` | test | External artifact |
| `terracotta-toolkit-api-internal` | test | External artifact |
| `dragon-rider-test` | test | [dragon-rider-test](../dragon-rider-test/AGENTS.md) |
| `junit` | test | External artifact |
| `jcl-over-slf4j` | test | External artifact |
| `logback-classic` | test | External artifact |

## Implementation and test entry points

- [src/main/java/org/dragonrider/cache](src/main/java/org/dragonrider/cache/AGENTS.md): Feature/property cache-provider integration. Ehcache dependency integration for caching and feature/property stores, plus an unfinished event adapter and Terracotta test configuration.
- [src/main/java/org/dragonrider/ravenroost](src/main/java/org/dragonrider/ravenroost/AGENTS.md): Backend connection, constants, mapping, or integration types. Ehcache dependency integration for caching and feature/property stores, plus an unfinished event adapter and Terracotta test configuration.
- [src/main/java/org/dragonrider/store](src/main/java/org/dragonrider/store/AGENTS.md): Persistence adapter implementations for this module. Ehcache dependency integration for caching and feature/property stores, plus an unfinished event adapter and Terracotta test configuration.

Test package guides: [src/test/java/org/dragonrider/cache](src/test/java/org/dragonrider/cache/AGENTS.md), [src/test/java/org/dragonrider/store](src/test/java/org/dragonrider/store/AGENTS.md), [src/test/java/org/dragonrider/terracotta/it](src/test/java/org/dragonrider/terracotta/it/AGENTS.md).

Module-level build plugins: `properties-maven-plugin`, `maven-failsafe-plugin`. Parent plugins are inherited as described in the project guide.

For code changes, inspect the existing module tests and backend fixtures first. From the project directory, the unit-test selection pattern is `mvn -pl dragon-rider-store-raven-roost -am test -Dmaven.test.skip=false -DskipITs=true`; use `verify` with `-DskipITs=false` only when the integration setup is ready. These commands are unverified in this environment; see the parent guide for source-header side effects and snapshot build limitations.

## Immediate subdirectories

| Child guide | Responsibility | Original files below |
| --- | --- | ---: |
| [src/](src/AGENTS.md) | Maven source layout for dragon-rider-store-raven-roost, separating production code/resources, test fixtures, and any local documentation/license assets. | 21 |

## Direct files

| File | Responsibility and useful details |
| --- | --- |
| [.gitignore](.gitignore) | Module-local ignore patterns for generated/build or IDE files. |
| [pom.xml](pom.xml) | Module Maven descriptor: coordinates, dependencies/scopes, and any build overrides. |
