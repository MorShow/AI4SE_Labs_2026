<!-- Hierarchical repository guide. Keep paths and responsibilities aligned with the source. -->
# Agent guide: dragon-rider/dragon-rider-store-phoenix-nest

Redis/Jedis feature/property/audit storage and cache manager, with connection pooling and Sentinel support.

Parent context: [../AGENTS.md](../AGENTS.md). Project overview: [architecture/build guide](../AGENTS.md).

## Module relationships

- Parent build: [project architecture and build guide](../AGENTS.md).
- Maven artifact: `org.dragon-rider:dragon-rider-store-phoenix-nest`; declared/inherited version `1.8.3`.
- Reactor membership: listed in the parent POM.

The POM starts Redis in pre-integration-test and shuts it down in post-integration-test, with Failsafe goals as well as inherited test execution. Use verify when exercising that lifecycle so teardown phases run.

| Direct dependency | Scope | Local guide, when present |
| --- | --- | --- |
| `dragon-rider-core` | compile | [dragon-rider-core](../dragon-rider-core/AGENTS.md) |
| `dragon-rider-utils-json` | compile | [dragon-rider-utils-json](../dragon-rider-utils-json/AGENTS.md) |
| `jedis` | compile | External artifact |
| `jansi` | compile | External artifact |
| `dragon-rider-test` | test | [dragon-rider-test](../dragon-rider-test/AGENTS.md) |
| `junit` | test | External artifact |
| `jcl-over-slf4j` | test | External artifact |
| `logback-classic` | test | External artifact |

## Implementation and test entry points

- [src/main/java/org/dragonrider/cache](src/main/java/org/dragonrider/cache/AGENTS.md): Feature/property cache-provider integration. Redis/Jedis feature/property/audit storage and cache manager, with connection pooling and Sentinel support.
- [src/main/java/org/dragonrider/phoenixnest](src/main/java/org/dragonrider/phoenixnest/AGENTS.md): Backend connection, constants, mapping, or integration types. Redis/Jedis feature/property/audit storage and cache manager, with connection pooling and Sentinel support.
- [src/main/java/org/dragonrider/store](src/main/java/org/dragonrider/store/AGENTS.md): Persistence adapter implementations for this module. Redis/Jedis feature/property/audit storage and cache manager, with connection pooling and Sentinel support.

Test package guides: [src/test/java/org/dragonrider/cache](src/test/java/org/dragonrider/cache/AGENTS.md), [src/test/java/org/dragonrider/cache/it](src/test/java/org/dragonrider/cache/it/AGENTS.md), [src/test/java/org/dragonrider/store/it](src/test/java/org/dragonrider/store/it/AGENTS.md).

Module-level build plugins: `redis-maven-plugin`, `maven-failsafe-plugin`, `maven-compiler-plugin`. Parent plugins are inherited as described in the project guide.

For code changes, inspect the existing module tests and backend fixtures first. From the project directory, the unit-test selection pattern is `mvn -pl dragon-rider-store-phoenix-nest -am test -Dmaven.test.skip=false -DskipITs=true`; use `verify` with `-DskipITs=false` only when the integration setup is ready. These commands are unverified in this environment; see the parent guide for source-header side effects and snapshot build limitations.

## Immediate subdirectories

| Child guide | Responsibility | Original files below |
| --- | --- | ---: |
| [src/](src/AGENTS.md) | Maven source layout for dragon-rider-store-phoenix-nest, separating production code/resources, test fixtures, and any local documentation/license assets. | 17 |

## Direct files

| File | Responsibility and useful details |
| --- | --- |
| [pom.xml](pom.xml) | Module Maven descriptor: coordinates, dependencies/scopes, and any build overrides. |
