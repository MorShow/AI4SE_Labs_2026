<!-- Hierarchical repository guide. Keep paths and responsibilities aligned with the source. -->
# Agent guide: dragon-rider/dragon-rider-store-rune-coffer

JSR-107/JCache cache-manager abstraction and feature/property stores reused by the Ignite and Hazelcast integrations.

Parent context: [../AGENTS.md](../AGENTS.md). Project overview: [architecture/build guide](../AGENTS.md).

## Module relationships

- Parent build: [project architecture and build guide](../AGENTS.md).
- Maven artifact: `org.dragon-rider:dragon-rider-store-rune-coffer`; declared/inherited version `1.8.3`.
- Reactor membership: listed in the parent POM.

Provider behavior is tested with the cache reference implementation and Ehcache-oriented fixtures. This artifact is a shared dependency of storm-forge and ember-forge; preserve the common JCache contract.

| Direct dependency | Scope | Local guide, when present |
| --- | --- | --- |
| `dragon-rider-core` | compile | [dragon-rider-core](../dragon-rider-core/AGENTS.md) |
| `cache-api` | compile | External artifact |
| `cache-ri-impl` | test | External artifact |
| `ehcache` | test | External artifact |
| `hazelcast` | test | External artifact |
| `dragon-rider-test` | test | [dragon-rider-test](../dragon-rider-test/AGENTS.md) |
| `junit` | test | External artifact |
| `jcl-over-slf4j` | test | External artifact |
| `logback-classic` | test | External artifact |
| `jansi` | compile | External artifact |

## Implementation and test entry points

- [src/main/java/org/dragonrider/cache](src/main/java/org/dragonrider/cache/AGENTS.md): Feature/property cache-provider integration. JSR-107/JCache cache-manager abstraction and feature/property stores reused by the Ignite and Hazelcast integrations.
- [src/main/java/org/dragonrider/store](src/main/java/org/dragonrider/store/AGENTS.md): Persistence adapter implementations for this module. JSR-107/JCache cache-manager abstraction and feature/property stores reused by the Ignite and Hazelcast integrations.

Test package guides: [src/test/java/org/dragonrider/cache](src/test/java/org/dragonrider/cache/AGENTS.md), [src/test/java/org/dragonrider/cache/store](src/test/java/org/dragonrider/cache/store/AGENTS.md), [src/test/java/org/dragonrider/propertystore](src/test/java/org/dragonrider/propertystore/AGENTS.md).

Module-level build plugins: `maven-compiler-plugin`. Parent plugins are inherited as described in the project guide.

For code changes, inspect the existing module tests and backend fixtures first. From the project directory, the unit-test selection pattern is `mvn -pl dragon-rider-store-rune-coffer -am test -Dmaven.test.skip=false -DskipITs=true`; use `verify` with `-DskipITs=false` only when the integration setup is ready. These commands are unverified in this environment; see the parent guide for source-header side effects and snapshot build limitations.

## Immediate subdirectories

| Child guide | Responsibility | Original files below |
| --- | --- | ---: |
| [src/](src/AGENTS.md) | Maven source layout for dragon-rider-store-rune-coffer, separating production code/resources, test fixtures, and any local documentation/license assets. | 14 |

## Direct files

| File | Responsibility and useful details |
| --- | --- |
| [.gitignore](.gitignore) | Module-local ignore patterns for generated/build or IDE files. |
| [pom.xml](pom.xml) | Module Maven descriptor: coordinates, dependencies/scopes, and any build overrides. |
