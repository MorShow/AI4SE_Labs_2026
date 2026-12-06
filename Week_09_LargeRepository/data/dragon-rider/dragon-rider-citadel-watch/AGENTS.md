<!-- Hierarchical repository guide. Keep paths and responsibilities aligned with the source. -->
# Agent guide: dragon-rider/dragon-rider-citadel-watch

JMX management integration: Spring-exported MBeans expose feature operations; the remote client classes are placeholders.

Parent context: [../AGENTS.md](../AGENTS.md). Project overview: [architecture/build guide](../AGENTS.md).

## Module relationships

- Parent build: [project architecture and build guide](../AGENTS.md).
- Maven artifact: `org.dragon-rider:dragon-rider-citadel-watch`; declared/inherited version `1.8.3`.
- Reactor membership: listed in the parent POM.

DRAGONRIDERMBean and RelicVaultMBeanSpring contain the working management surface. RelicVaultMBean is empty, as are the three classes under citadelwatch/client; their names do not indicate implemented remote stores.

| Direct dependency | Scope | Local guide, when present |
| --- | --- | --- |
| `dragon-rider-core` | compile | [dragon-rider-core](../dragon-rider-core/AGENTS.md) |
| `spring-context` | compile | External artifact |
| `junit` | test | External artifact |
| `dragon-rider-test` | test | [dragon-rider-test](../dragon-rider-test/AGENTS.md) |
| `jcl-over-slf4j` | test | External artifact |
| `logback-classic` | test | External artifact |
| `spring-test` | test | External artifact |

## Implementation and test entry points

- [src/main/java/org/dragonrider/citadelwatch](src/main/java/org/dragonrider/citadelwatch/AGENTS.md): Spring-managed JMX feature operations and facade MBean; RelicVaultMBean is an empty placeholder.
- [src/main/java/org/dragonrider/citadelwatch/client](src/main/java/org/dragonrider/citadelwatch/client/AGENTS.md): Three empty remote-client placeholder classes; there is no remote store behavior here yet.

Test package guides: [src/test/java/org/dragonrider/citadelwatch](src/test/java/org/dragonrider/citadelwatch/AGENTS.md), [src/test/java/org/dragonrider/citadelwatch/client](src/test/java/org/dragonrider/citadelwatch/client/AGENTS.md).

For code changes, inspect the existing module tests and backend fixtures first. From the project directory, the unit-test selection pattern is `mvn -pl dragon-rider-citadel-watch -am test -Dmaven.test.skip=false -DskipITs=true`; use `verify` with `-DskipITs=false` only when the integration setup is ready. These commands are unverified in this environment; see the parent guide for source-header side effects and snapshot build limitations.

## Immediate subdirectories

| Child guide | Responsibility | Original files below |
| --- | --- | ---: |
| [src/](src/AGENTS.md) | Maven source layout for dragon-rider-citadel-watch, separating production code/resources, test fixtures, and any local documentation/license assets. | 15 |

## Direct files

| File | Responsibility and useful details |
| --- | --- |
| [pom.xml](pom.xml) | Module Maven descriptor: coordinates, dependencies/scopes, and any build overrides. |
| [README.md](README.md) | Existing module usage/examples; cross-check against local implementation and POM because some examples use transformed names or old versions. |
