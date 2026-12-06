<!-- Hierarchical repository guide. Keep paths and responsibilities aligned with the source. -->
# Agent guide: dragon-rider/dragon-rider-store-titan-vault

Couchbase feature/property stores, connection and JSON document mapping; its event class is a view-query example rather than an EventRepository implementation.

Parent context: [../AGENTS.md](../AGENTS.md). Project overview: [architecture/build guide](../AGENTS.md).

## Module relationships

- Parent build: [project architecture and build guide](../AGENTS.md).
- Maven artifact: `org.dragon-rider:dragon-rider-store-titan-vault`; declared/inherited version `1.8.3`.
- Reactor membership: listed in the parent POM.

README.md describes bucket/index setup. EventRepositoryTitanVault does not implement the audit repository interface; it only contains queryView. Treat feature/property storage separately from event support.

| Direct dependency | Scope | Local guide, when present |
| --- | --- | --- |
| `dragon-rider-core` | compile | [dragon-rider-core](../dragon-rider-core/AGENTS.md) |
| `dragon-rider-utils-json` | compile | [dragon-rider-utils-json](../dragon-rider-utils-json/AGENTS.md) |
| `jcl-over-slf4j` | compile | External artifact |
| `logback-classic` | compile | External artifact |
| `java-client` | compile | External artifact |
| `dragon-rider-test` | test | [dragon-rider-test](../dragon-rider-test/AGENTS.md) |
| `junit` | test | External artifact |

## Implementation and test entry points

- [src/main/java/org/dragonrider/titanvault](src/main/java/org/dragonrider/titanvault/AGENTS.md): Backend connection, constants, mapping, or integration types. Couchbase feature/property stores, connection and JSON document mapping; its event class is a view-query example rather than an EventRepository implementation.
- [src/main/java/org/dragonrider/titanvault/mapper](src/main/java/org/dragonrider/titanvault/mapper/AGENTS.md): Backend-specific feature/property/event conversion and document/row mapping. Couchbase feature/property stores, connection and JSON document mapping; its event class is a view-query example rather than an EventRepository implementation.
- [src/main/java/org/dragonrider/titanvault/store](src/main/java/org/dragonrider/titanvault/store/AGENTS.md): Persistence adapter implementations for this module. Couchbase feature/property stores, connection and JSON document mapping; its event class is a view-query example rather than an EventRepository implementation.

Test package guides: [src/test/java/org/dragonrider/titanvault/test](src/test/java/org/dragonrider/titanvault/test/AGENTS.md).

For code changes, inspect the existing module tests and backend fixtures first. From the project directory, the unit-test selection pattern is `mvn -pl dragon-rider-store-titan-vault -am test -Dmaven.test.skip=false -DskipITs=true`; use `verify` with `-DskipITs=false` only when the integration setup is ready. These commands are unverified in this environment; see the parent guide for source-header side effects and snapshot build limitations.

## Immediate subdirectories

| Child guide | Responsibility | Original files below |
| --- | --- | ---: |
| [src/](src/AGENTS.md) | Maven source layout for dragon-rider-store-titan-vault, separating production code/resources, test fixtures, and any local documentation/license assets. | 10 |

## Direct files

| File | Responsibility and useful details |
| --- | --- |
| [pom.xml](pom.xml) | Module Maven descriptor: coordinates, dependencies/scopes, and any build overrides. |
| [README.md](README.md) | Existing module usage/examples; cross-check against local implementation and POM because some examples use transformed names or old versions. |
