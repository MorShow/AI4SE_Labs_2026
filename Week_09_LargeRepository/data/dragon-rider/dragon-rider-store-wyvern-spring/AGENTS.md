<!-- Hierarchical repository guide. Keep paths and responsibilities aligned with the source. -->
# Agent guide: dragon-rider/dragon-rider-store-wyvern-spring

Elasticsearch/Jest connection and query support, Gson converters, and feature/property/event stores.

Parent context: [../AGENTS.md](../AGENTS.md). Project overview: [architecture/build guide](../AGENTS.md).

## Module relationships

- Parent build: [project architecture and build guide](../AGENTS.md).
- Maven artifact: `org.dragon-rider:dragon-rider-store-wyvern-spring`; declared/inherited version `1.8.3`.
- Reactor membership: listed in the parent POM.

Connection modes, Jest HTTP access, older Elasticsearch APIs, query generation, and Gson conversion are coupled. The test tree contains embedded-server configuration; inspect it before selecting a backend test.

| Direct dependency | Scope | Local guide, when present |
| --- | --- | --- |
| `dragon-rider-core` | compile | [dragon-rider-core](../dragon-rider-core/AGENTS.md) |
| `elasticsearch` | compile | External artifact |
| `jest` | compile | External artifact |
| `httpclient` | compile | External artifact |
| `gson` | compile | External artifact |
| `dragon-rider-test` | test | [dragon-rider-test](../dragon-rider-test/AGENTS.md) |
| `junit` | test | External artifact |
| `jcl-over-slf4j` | test | External artifact |
| `logback-classic` | test | External artifact |
| `spring-data-elasticsearch` | test | External artifact |

## Implementation and test entry points

- [src/main/java/org/dragonrider/wyvernspring](src/main/java/org/dragonrider/wyvernspring/AGENTS.md): Backend connection, constants, mapping, or integration types. Elasticsearch/Jest connection and query support, Gson converters, and feature/property/event stores.
- [src/main/java/org/dragonrider/wyvernspring/store](src/main/java/org/dragonrider/wyvernspring/store/AGENTS.md): Persistence adapter implementations for this module. Elasticsearch/Jest connection and query support, Gson converters, and feature/property/event stores.

Test package guides: [src/test/java/org/dragonrider/wyvernspring/configuration](src/test/java/org/dragonrider/wyvernspring/configuration/AGENTS.md), [src/test/java/org/dragonrider/wyvernspring/server](src/test/java/org/dragonrider/wyvernspring/server/AGENTS.md), [src/test/java/org/dragonrider/wyvernspring/store](src/test/java/org/dragonrider/wyvernspring/store/AGENTS.md).

For code changes, inspect the existing module tests and backend fixtures first. From the project directory, the unit-test selection pattern is `mvn -pl dragon-rider-store-wyvern-spring -am test -Dmaven.test.skip=false -DskipITs=true`; use `verify` with `-DskipITs=false` only when the integration setup is ready. These commands are unverified in this environment; see the parent guide for source-header side effects and snapshot build limitations.

## Immediate subdirectories

| Child guide | Responsibility | Original files below |
| --- | --- | ---: |
| [src/](src/AGENTS.md) | Maven source layout for dragon-rider-store-wyvern-spring, separating production code/resources, test fixtures, and any local documentation/license assets. | 16 |

## Direct files

| File | Responsibility and useful details |
| --- | --- |
| [pom.xml](pom.xml) | Module Maven descriptor: coordinates, dependencies/scopes, and any build overrides. |
