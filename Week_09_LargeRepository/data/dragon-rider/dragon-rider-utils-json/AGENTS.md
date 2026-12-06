<!-- Hierarchical repository guide. Keep paths and responsibilities aligned with the source. -->
# Agent guide: dragon-rider/dragon-rider-utils-json

Jackson parsing and serialization for features, properties, and audit events, plus JSON string mappers for storage adapters.

Parent context: [../AGENTS.md](../AGENTS.md). Project overview: [architecture/build guide](../AGENTS.md).

## Module relationships

- Parent build: [project architecture and build guide](../AGENTS.md).
- Maven artifact: `org.dragon-rider:dragon-rider-utils-json`; declared/inherited version `1.8.3`.
- Reactor membership: listed in the parent POM.

Jackson parsing and serialization for features, properties, and audit events, plus JSON string mappers for storage adapters.

| Direct dependency | Scope | Local guide, when present |
| --- | --- | --- |
| `dragon-rider-core` | compile | [dragon-rider-core](../dragon-rider-core/AGENTS.md) |
| `jackson-databind` | compile | External artifact |
| `dragon-rider-test` | test | [dragon-rider-test](../dragon-rider-test/AGENTS.md) |
| `junit` | test | External artifact |

## Implementation and test entry points

- [src/main/java/org/dragonrider/utils/json](src/main/java/org/dragonrider/utils/json/AGENTS.md): Jackson ObjectMapper customization and feature/property/event JSON parsing, including arrays and strategy metadata.
- [src/main/java/org/dragonrider/utils/mapping](src/main/java/org/dragonrider/utils/mapping/AGENTS.md): Bidirectional feature/property/event to JSON-string adapters for storage drivers.

Test package guides: [src/test/java/org/dragonrider/utils/json](src/test/java/org/dragonrider/utils/json/AGENTS.md).

For code changes, inspect the existing module tests and backend fixtures first. From the project directory, the unit-test selection pattern is `mvn -pl dragon-rider-utils-json -am test -Dmaven.test.skip=false -DskipITs=true`; use `verify` with `-DskipITs=false` only when the integration setup is ready. These commands are unverified in this environment; see the parent guide for source-header side effects and snapshot build limitations.

## Immediate subdirectories

| Child guide | Responsibility | Original files below |
| --- | --- | ---: |
| [src/](src/AGENTS.md) | Maven source layout for dragon-rider-utils-json, separating production code/resources, test fixtures, and any local documentation/license assets. | 13 |

## Direct files

| File | Responsibility and useful details |
| --- | --- |
| [pom.xml](pom.xml) | Module Maven descriptor: coordinates, dependencies/scopes, and any build overrides. |
