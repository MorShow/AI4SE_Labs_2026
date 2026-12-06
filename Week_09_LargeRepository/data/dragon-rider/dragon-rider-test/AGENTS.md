<!-- Hierarchical repository guide. Keep paths and responsibilities aligned with the source. -->
# Agent guide: dragon-rider/dragon-rider-test

Reusable JUnit 4 contract suites, assertion helpers, security doubles, and a common XML dataset for adapter tests.

Parent context: [../AGENTS.md](../AGENTS.md). Project overview: [architecture/build guide](../AGENTS.md).

## Module relationships

- Parent build: [project architecture and build guide](../AGENTS.md).
- Maven artifact: `org.dragon-rider:dragon-rider-test`; declared/inherited version `1.8.3`.
- Reactor membership: listed in the parent POM.

Although named test, this module deliberately publishes JUnit helpers from src/main/java and fixtures from src/main/resources. Storage modules depend on this artifact in test scope.

| Direct dependency | Scope | Local guide, when present |
| --- | --- | --- |
| `dragon-rider-core` | compile | [dragon-rider-core](../dragon-rider-core/AGENTS.md) |
| `jcl-over-slf4j` | compile | External artifact |
| `logback-classic` | compile | External artifact |
| `junit` | compile | External artifact |
| `hsqldb` | test | External artifact |
| `mockito-all` | test | External artifact |
| `spring-jdbc` | test | External artifact |

## Implementation and test entry points

- [src/main/java/org/dragonrider/test](src/main/java/org/dragonrider/test/AGENTS.md): Shared assertions and constants for the standard adapter-test dataset.
- [src/main/java/org/dragonrider/test/audit](src/main/java/org/dragonrider/test/audit/AGENTS.md): Reusable audit repository contract tests for writes, searches, statistics, charts, and purges.
- [src/main/java/org/dragonrider/test/cache](src/main/java/org/dragonrider/test/cache/AGENTS.md): Reusable JUnit cache-manager contract suite.
- [src/main/java/org/dragonrider/test/propertystore](src/main/java/org/dragonrider/test/propertystore/AGENTS.md): Reusable property-store contract suite for validation, CRUD, fixed values, imports, and clearing.
- [src/main/java/org/dragonrider/test/security](src/main/java/org/dragonrider/test/security/AGENTS.md): Configurable authorization-manager test double.
- [src/main/java/org/dragonrider/test/store](src/main/java/org/dragonrider/test/store/AGENTS.md): Reusable feature-store contract suite for CRUD, roles, groups, imports, and schema behavior.

Test package guides: [src/test/java/org/dragonrider/test/security](src/test/java/org/dragonrider/test/security/AGENTS.md), [src/test/java/org/dragonrider/test/store](src/test/java/org/dragonrider/test/store/AGENTS.md).

For code changes, inspect the existing module tests and backend fixtures first. From the project directory, the unit-test selection pattern is `mvn -pl dragon-rider-test -am test -Dmaven.test.skip=false -DskipITs=true`; use `verify` with `-DskipITs=false` only when the integration setup is ready. These commands are unverified in this environment; see the parent guide for source-header side effects and snapshot build limitations.

## Immediate subdirectories

| Child guide | Responsibility | Original files below |
| --- | --- | ---: |
| [src/](src/AGENTS.md) | Maven source layout for dragon-rider-test, separating production code/resources, test fixtures, and any local documentation/license assets. | 24 |

## Direct files

| File | Responsibility and useful details |
| --- | --- |
| [.gitignore](.gitignore) | Module-local ignore patterns for generated/build or IDE files. |
| [pom.xml](pom.xml) | Module Maven descriptor: coordinates, dependencies/scopes, and any build overrides. |
