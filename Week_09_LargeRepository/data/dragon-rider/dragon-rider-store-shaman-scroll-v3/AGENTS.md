<!-- Hierarchical repository guide. Keep paths and responsibilities aligned with the source. -->
# Agent guide: dragon-rider/dragon-rider-store-shaman-scroll-v3

MongoDB driver v3 document builders and mappers, feature/property/event stores, and Fongo-backed tests.

Parent context: [../AGENTS.md](../AGENTS.md). Project overview: [architecture/build guide](../AGENTS.md).

## Module relationships

- Parent build: [project architecture and build guide](../AGENTS.md).
- Maven artifact: `org.dragon-rider:dragon-rider-store-shaman-scroll-v3`; declared/inherited version `1.8.3`.
- Reactor membership: listed in the parent POM.

The Mongo driver is provided scope. Tests use Fongo rather than establishing that a live Mongo deployment works. Preserve BSON document shape and feature/property conversion together.

| Direct dependency | Scope | Local guide, when present |
| --- | --- | --- |
| `dragon-rider-core` | compile | [dragon-rider-core](../dragon-rider-core/AGENTS.md) |
| `mongo-java-driver` | provided | External artifact |
| `dragon-rider-test` | test | [dragon-rider-test](../dragon-rider-test/AGENTS.md) |
| `junit` | test | External artifact |
| `jcl-over-slf4j` | test | External artifact |
| `logback-classic` | test | External artifact |
| `fongo` | test | External artifact |
| `spring-test` | test | External artifact |

## Implementation and test entry points

- [src/main/java/org/dragonrider/mongo](src/main/java/org/dragonrider/mongo/AGENTS.md): Backend connection, constants, mapping, or integration types. MongoDB driver v3 document builders and mappers, feature/property/event stores, and Fongo-backed tests.
- [src/main/java/org/dragonrider/mongo/mapper](src/main/java/org/dragonrider/mongo/mapper/AGENTS.md): Backend-specific feature/property/event conversion and document/row mapping. MongoDB driver v3 document builders and mappers, feature/property/event stores, and Fongo-backed tests.
- [src/main/java/org/dragonrider/mongo/store](src/main/java/org/dragonrider/mongo/store/AGENTS.md): Persistence adapter implementations for this module. MongoDB driver v3 document builders and mappers, feature/property/event stores, and Fongo-backed tests.

Test package guides: [src/test/java/org/dragonrider/test/store](src/test/java/org/dragonrider/test/store/AGENTS.md).

For code changes, inspect the existing module tests and backend fixtures first. From the project directory, the unit-test selection pattern is `mvn -pl dragon-rider-store-shaman-scroll-v3 -am test -Dmaven.test.skip=false -DskipITs=true`; use `verify` with `-DskipITs=false` only when the integration setup is ready. These commands are unverified in this environment; see the parent guide for source-header side effects and snapshot build limitations.

## Immediate subdirectories

| Child guide | Responsibility | Original files below |
| --- | --- | ---: |
| [src/](src/AGENTS.md) | Maven source layout for dragon-rider-store-shaman-scroll-v3, separating production code/resources, test fixtures, and any local documentation/license assets. | 15 |

## Direct files

| File | Responsibility and useful details |
| --- | --- |
| [.gitignore](.gitignore) | Module-local ignore patterns for generated/build or IDE files. |
| [pom.xml](pom.xml) | Module Maven descriptor: coordinates, dependencies/scopes, and any build overrides. |
