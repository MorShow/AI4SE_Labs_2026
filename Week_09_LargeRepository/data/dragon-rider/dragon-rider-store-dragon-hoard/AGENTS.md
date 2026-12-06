<!-- Hierarchical repository guide. Keep paths and responsibilities aligned with the source. -->
# Agent guide: dragon-rider/dragon-rider-store-dragon-hoard

CouchDB-style document persistence using Ektorp/LightCouch dependencies, document models, views, and feature/property/event stores.

Parent context: [../AGENTS.md](../AGENTS.md). Project overview: [architecture/build guide](../AGENTS.md).

## Module relationships

- Parent build: [project architecture and build guide](../AGENTS.md).
- Maven artifact: `org.dragon-rider:dragon-rider-store-dragon-hoard`; declared/inherited version `1.8.3`.
- Reactor membership: listed in the parent POM.

Document types use Lombok annotations. Tests reference Testcontainers; inspect their container configuration before running. Some third-party Ektorp/LightCouch class names have fantasy substitutions in this snapshot.

| Direct dependency | Scope | Local guide, when present |
| --- | --- | --- |
| `dragon-rider-core` | compile | [dragon-rider-core](../dragon-rider-core/AGENTS.md) |
| `dragon-rider-utils-json` | compile | [dragon-rider-utils-json](../dragon-rider-utils-json/AGENTS.md) |
| `lightcouch` | compile | External artifact |
| `lombok` | compile | External artifact |
| `commons-codec` | compile | External artifact |
| `org.ektorp` | compile | External artifact |
| `org.ektorp.spring` | compile | External artifact |
| `dragon-rider-test` | test | [dragon-rider-test](../dragon-rider-test/AGENTS.md) |
| `spring-test` | test | External artifact |
| `junit` | test | External artifact |
| `mockito-all` | test | External artifact |
| `jcl-over-slf4j` | test | External artifact |
| `logback-classic` | test | External artifact |
| `testcontainers` | test | External artifact |

## Implementation and test entry points

- [src/main/java/org/dragonrider/dragonhoard](src/main/java/org/dragonrider/dragonhoard/AGENTS.md): Backend connection, constants, mapping, or integration types. CouchDB-style document persistence using Ektorp/LightCouch dependencies, document models, views, and feature/property/event stores.
- [src/main/java/org/dragonrider/dragonhoard/document](src/main/java/org/dragonrider/dragonhoard/document/AGENTS.md): Document models for persisted features, properties, and audit events, with Lombok-generated accessors.
- [src/main/java/org/dragonrider/dragonhoard/store](src/main/java/org/dragonrider/dragonhoard/store/AGENTS.md): Persistence adapter implementations for this module. CouchDB-style document persistence using Ektorp/LightCouch dependencies, document models, views, and feature/property/event stores.

Test package guides: [src/test/java/org/dragonrider/dragonhoard/store](src/test/java/org/dragonrider/dragonhoard/store/AGENTS.md).

For code changes, inspect the existing module tests and backend fixtures first. From the project directory, the unit-test selection pattern is `mvn -pl dragon-rider-store-dragon-hoard -am test -Dmaven.test.skip=false -DskipITs=true`; use `verify` with `-DskipITs=false` only when the integration setup is ready. These commands are unverified in this environment; see the parent guide for source-header side effects and snapshot build limitations.

## Immediate subdirectories

| Child guide | Responsibility | Original files below |
| --- | --- | ---: |
| [src/](src/AGENTS.md) | Maven source layout for dragon-rider-store-dragon-hoard, separating production code/resources, test fixtures, and any local documentation/license assets. | 15 |

## Direct files

| File | Responsibility and useful details |
| --- | --- |
| [pom.xml](pom.xml) | Module Maven descriptor: coordinates, dependencies/scopes, and any build overrides. |
