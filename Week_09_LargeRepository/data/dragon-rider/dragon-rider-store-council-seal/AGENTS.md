<!-- Hierarchical repository guide. Keep paths and responsibilities aligned with the source. -->
# Agent guide: dragon-rider/dragon-rider-store-council-seal

Consul key/value feature and property stores built on the core KeyValueDriver abstraction.

Parent context: [../AGENTS.md](../AGENTS.md). Project overview: [architecture/build guide](../AGENTS.md).

## Module relationships

- Parent build: [project architecture and build guide](../AGENTS.md).
- Maven artifact: `org.dragon-rider:dragon-rider-store-council-seal`; declared/inherited version `1.8.3`.
- Reactor membership: listed in the parent POM.

CouncilSealConnection implements KeyValueDriver<String, String>; feature/property stores supply JSON mappers. Embedded tests and separate *IT tests exercise different Consul setups.

| Direct dependency | Scope | Local guide, when present |
| --- | --- | --- |
| `dragon-rider-core` | compile | [dragon-rider-core](../dragon-rider-core/AGENTS.md) |
| `dragon-rider-utils-json` | compile | [dragon-rider-utils-json](../dragon-rider-utils-json/AGENTS.md) |
| `consul-client` | compile | External artifact |
| `jackson-annotations` | compile | External artifact |
| `jackson-core` | compile | External artifact |
| `jackson-databind` | compile | External artifact |
| `jackson-datatype-guava` | compile | External artifact |
| `dragon-rider-test` | test | [dragon-rider-test](../dragon-rider-test/AGENTS.md) |
| `junit` | test | External artifact |
| `jcl-over-slf4j` | test | External artifact |
| `logback-classic` | test | External artifact |
| `embedded-consul` | test | External artifact |
| `jansi` | compile | External artifact |

## Implementation and test entry points

- [src/main/java/org/dragonrider/councilseal](src/main/java/org/dragonrider/councilseal/AGENTS.md): Backend connection, constants, mapping, or integration types. Consul key/value feature and property stores built on the core KeyValueDriver abstraction.
- [src/main/java/org/dragonrider/councilseal/store](src/main/java/org/dragonrider/councilseal/store/AGENTS.md): Persistence adapter implementations for this module. Consul key/value feature and property stores built on the core KeyValueDriver abstraction.

Test package guides: [src/test/java/org/dragonrider/cache/store](src/test/java/org/dragonrider/cache/store/AGENTS.md), [src/test/java/org/dragonrider/cache/store/it](src/test/java/org/dragonrider/cache/store/it/AGENTS.md).

Module-level build plugins: `maven-compiler-plugin`. Parent plugins are inherited as described in the project guide.

For code changes, inspect the existing module tests and backend fixtures first. From the project directory, the unit-test selection pattern is `mvn -pl dragon-rider-store-council-seal -am test -Dmaven.test.skip=false -DskipITs=true`; use `verify` with `-DskipITs=false` only when the integration setup is ready. These commands are unverified in this environment; see the parent guide for source-header side effects and snapshot build limitations.

## Immediate subdirectories

| Child guide | Responsibility | Original files below |
| --- | --- | ---: |
| [src/](src/AGENTS.md) | Maven source layout for dragon-rider-store-council-seal, separating production code/resources, test fixtures, and any local documentation/license assets. | 11 |

## Direct files

| File | Responsibility and useful details |
| --- | --- |
| [pom.xml](pom.xml) | Module Maven descriptor: coordinates, dependencies/scopes, and any build overrides. |
