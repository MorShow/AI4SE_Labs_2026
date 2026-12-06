<!-- Hierarchical repository guide. Keep paths and responsibilities aligned with the source. -->
# Agent guide: dragon-rider/dragon-rider-strategy-oracle-brew

Drools/KIE rule-engine strategy using request facts, rule files or a named knowledge base, and XML-configured examples.

Parent context: [../AGENTS.md](../AGENTS.md). Project overview: [architecture/build guide](../AGENTS.md).

## Module relationships

- Parent build: [project architecture and build guide](../AGENTS.md).
- Maven artifact: `org.dragon-rider:dragon-rider-strategy-oracle-brew`; declared/inherited version `1.8.3`.
- Reactor membership: listed in the parent POM.

Keep rule request facts and ToggleDoctrine evaluation compatible with both named KIE bases and explicit DRL-file initialization. Test fixtures include META-INF/kmodule.xml and a sample DRL rule.

| Direct dependency | Scope | Local guide, when present |
| --- | --- | --- |
| `dragon-rider-core` | compile | [dragon-rider-core](../dragon-rider-core/AGENTS.md) |
| `drools-core` | compile | External artifact |
| `drools-compiler` | compile | External artifact |
| `junit` | test | External artifact |

## Implementation and test entry points

- [src/main/java/org/dragonrider/oraclebrew](src/main/java/org/dragonrider/oraclebrew/AGENTS.md): Backend connection, constants, mapping, or integration types. Drools/KIE rule-engine strategy using request facts, rule files or a named knowledge base, and XML-configured examples.

Test package guides: [src/test/java/org/dragonrider/oraclebrew](src/test/java/org/dragonrider/oraclebrew/AGENTS.md).

Module-level build plugins: `maven-compiler-plugin`. Parent plugins are inherited as described in the project guide.

For code changes, inspect the existing module tests and backend fixtures first. From the project directory, the unit-test selection pattern is `mvn -pl dragon-rider-strategy-oracle-brew -am test -Dmaven.test.skip=false -DskipITs=true`; use `verify` with `-DskipITs=false` only when the integration setup is ready. These commands are unverified in this environment; see the parent guide for source-header side effects and snapshot build limitations.

## Immediate subdirectories

| Child guide | Responsibility | Original files below |
| --- | --- | ---: |
| [src/](src/AGENTS.md) | Maven source layout for dragon-rider-strategy-oracle-brew, separating production code/resources, test fixtures, and any local documentation/license assets. | 11 |

## Direct files

| File | Responsibility and useful details |
| --- | --- |
| [pom.xml](pom.xml) | Module Maven descriptor: coordinates, dependencies/scopes, and any build overrides. |
