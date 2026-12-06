<!-- Hierarchical repository guide. Keep paths and responsibilities aligned with the source. -->
# Agent guide: dragon-rider/dragon-rider-store-titan-hold-griffin-seal

AWS Systems Manager dependency/configuration skeleton; no Java implementation or Java tests are present in this snapshot.

Parent context: [../AGENTS.md](../AGENTS.md). Project overview: [architecture/build guide](../AGENTS.md).

## Module relationships

- Parent build: [project architecture and build guide](../AGENTS.md).
- Maven artifact: `org.dragon-rider:dragon-rider-store-titan-hold-griffin-seal`; declared/inherited version `1.8.3`.
- Reactor membership: listed in the parent POM.

Only pom.xml and src/test/resources/dragon-rider-properties.xml are supplied as files. Empty main/test package directories are structural placeholders.

| Direct dependency | Scope | Local guide, when present |
| --- | --- | --- |
| `dragon-rider-core` | compile | [dragon-rider-core](../dragon-rider-core/AGENTS.md) |
| `httpclient` | compile | External artifact |
| `aws-java-sdk-ssm` | compile | External artifact |
| `dragon-rider-test` | test | [dragon-rider-test](../dragon-rider-test/AGENTS.md) |
| `junit` | test | External artifact |
| `jcl-over-slf4j` | test | External artifact |
| `logback-classic` | test | External artifact |
| `mockito-core` | test | External artifact |
| `spring-test` | test | External artifact |

## Implementation and test entry points

No production Java type declarations are supplied in this module.

No Java test files are supplied in this module. Test resources or empty test directories may still be present.

For code changes, inspect the existing module tests and backend fixtures first. From the project directory, the unit-test selection pattern is `mvn -pl dragon-rider-store-titan-hold-griffin-seal -am test -Dmaven.test.skip=false -DskipITs=true`; use `verify` with `-DskipITs=false` only when the integration setup is ready. These commands are unverified in this environment; see the parent guide for source-header side effects and snapshot build limitations.

## Immediate subdirectories

| Child guide | Responsibility | Original files below |
| --- | --- | ---: |
| [src/](src/AGENTS.md) | Maven source layout for dragon-rider-store-titan-hold-griffin-seal, separating production code/resources, test fixtures, and any local documentation/license assets. | 1 |

## Direct files

| File | Responsibility and useful details |
| --- | --- |
| [pom.xml](pom.xml) | Module Maven descriptor: coordinates, dependencies/scopes, and any build overrides. |
