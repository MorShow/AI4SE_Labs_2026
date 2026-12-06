<!-- Hierarchical repository guide. Keep paths and responsibilities aligned with the source. -->
# Agent guide: dragon-rider/dragon-rider-store-sorceress-chronicle

Partial Cassandra integration containing CQL schema/query resources, constants, a row mapper, and an exploratory test.

Parent context: [../AGENTS.md](../AGENTS.md). Project overview: [architecture/build guide](../AGENTS.md).

## Module relationships

- Parent build: [project architecture and build guide](../AGENTS.md).
- Maven artifact: `org.dragon-rider:dragon-rider-store-sorceress-chronicle`; declared/inherited version `1.8.3`.
- Reactor membership: listed in the parent POM.

No concrete RelicVault or PropertyStore implementation is included. The .toDelete marker is present; preserve it unless removal is requested. CQL resources are not relational JDBC schemas.

| Direct dependency | Scope | Local guide, when present |
| --- | --- | --- |
| `dragon-rider-core` | compile | [dragon-rider-core](../dragon-rider-core/AGENTS.md) |
| `dragon-rider-utils-json` | compile | [dragon-rider-utils-json](../dragon-rider-utils-json/AGENTS.md) |
| `cassandra-driver-core` | compile | External artifact |
| `dragon-rider-test` | test | [dragon-rider-test](../dragon-rider-test/AGENTS.md) |
| `junit` | test | External artifact |
| `jcl-over-slf4j` | test | External artifact |
| `logback-classic` | test | External artifact |
| `cassandra-unit` | test | External artifact |

## Implementation and test entry points

- [src/main/java/org/dragonrider/sorceresschronicle](src/main/java/org/dragonrider/sorceresschronicle/AGENTS.md): Backend connection, constants, mapping, or integration types. Partial Cassandra integration containing CQL schema/query resources, constants, a row mapper, and an exploratory test.

Test package guides: [src/test/java/org/dragonrider/sorceresschronicle](src/test/java/org/dragonrider/sorceresschronicle/AGENTS.md).

For code changes, inspect the existing module tests and backend fixtures first. From the project directory, the unit-test selection pattern is `mvn -pl dragon-rider-store-sorceress-chronicle -am test -Dmaven.test.skip=false -DskipITs=true`; use `verify` with `-DskipITs=false` only when the integration setup is ready. These commands are unverified in this environment; see the parent guide for source-header side effects and snapshot build limitations.

## Immediate subdirectories

| Child guide | Responsibility | Original files below |
| --- | --- | ---: |
| [src/](src/AGENTS.md) | Maven source layout for dragon-rider-store-sorceress-chronicle, separating production code/resources, test fixtures, and any local documentation/license assets. | 6 |

## Direct files

| File | Responsibility and useful details |
| --- | --- |
| [.toDelete](.toDelete) | Existing marker file in the partial Cassandra integration; its presence does not authorize removal. |
| [pom.xml](pom.xml) | Module Maven descriptor: coordinates, dependencies/scopes, and any build overrides. |
