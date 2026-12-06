<!-- Hierarchical repository guide. Keep paths and responsibilities aligned with the source. -->
# Agent guide: dragon-rider/dragon-rider-security-spring

Authorization adapter that obtains the current user and granted permissions from Spring Security.

Parent context: [../AGENTS.md](../AGENTS.md). Project overview: [architecture/build guide](../AGENTS.md).

## Module relationships

- Parent build: [project architecture and build guide](../AGENTS.md).
- Maven artifact: `org.dragon-rider:dragon-rider-security-spring`; declared/inherited version `1.8.3`.
- Reactor membership: listed in the parent POM.

Authorization adapter that obtains the current user and granted permissions from Spring Security.

| Direct dependency | Scope | Local guide, when present |
| --- | --- | --- |
| `dragon-rider-core` | compile | [dragon-rider-core](../dragon-rider-core/AGENTS.md) |
| `spring-context` | compile | External artifact |
| `spring-security-core` | compile | External artifact |
| `spring-security-web` | compile | External artifact |
| `spring-security-config` | compile | External artifact |
| `junit` | test | External artifact |
| `jcl-over-slf4j` | test | External artifact |
| `logback-classic` | test | External artifact |
| `spring-test` | test | External artifact |

## Implementation and test entry points

- [src/main/java/org/dragonrider/security](src/main/java/org/dragonrider/security/AGENTS.md): SpringSecurityAuthorisationManager adapts SecurityContextHolder authentication/authorities to core authorization.

Test package guides: [src/test/java/org/dragonrider/security/test](src/test/java/org/dragonrider/security/test/AGENTS.md).

For code changes, inspect the existing module tests and backend fixtures first. From the project directory, the unit-test selection pattern is `mvn -pl dragon-rider-security-spring -am test -Dmaven.test.skip=false -DskipITs=true`; use `verify` with `-DskipITs=false` only when the integration setup is ready. These commands are unverified in this environment; see the parent guide for source-header side effects and snapshot build limitations.

## Immediate subdirectories

| Child guide | Responsibility | Original files below |
| --- | --- | ---: |
| [src/](src/AGENTS.md) | Maven source layout for dragon-rider-security-spring, separating production code/resources, test fixtures, and any local documentation/license assets. | 7 |

## Direct files

| File | Responsibility and useful details |
| --- | --- |
| [pom.xml](pom.xml) | Module Maven descriptor: coordinates, dependencies/scopes, and any build overrides. |
