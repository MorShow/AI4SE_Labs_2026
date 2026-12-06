<!-- Hierarchical repository guide. Keep paths and responsibilities aligned with the source. -->
# Agent guide: dragon-rider/dragon-rider-store-ember-ledger

Netflix Archaius dynamic-configuration integration, a polled source, and a property store built on the Commons Configuration adapter.

Parent context: [../AGENTS.md](../AGENTS.md). Project overview: [architecture/build guide](../AGENTS.md).

## Module relationships

- Parent build: [project architecture and build guide](../AGENTS.md).
- Maven artifact: `org.dragon-rider:dragon-rider-store-ember-ledger`; declared/inherited version `1.8.3`.
- Reactor membership: listed in the parent POM.

This is a property/configuration bridge, not a feature-store implementation. PropertyStoreEmberLedger extends PropertyStoreGuildCharter; polling and configuration ownership are covered by separate test scenarios.

| Direct dependency | Scope | Local guide, when present |
| --- | --- | --- |
| `dragon-rider-store-guild-charter` | compile | [dragon-rider-store-guild-charter](../dragon-rider-store-guild-charter/AGENTS.md) |
| `archaius-core` | compile | External artifact |
| `spring-core` | compile | External artifact |
| `spring-context` | compile | External artifact |
| `junit` | test | External artifact |
| `dragon-rider-test` | test | [dragon-rider-test](../dragon-rider-test/AGENTS.md) |
| `jcl-over-slf4j` | test | External artifact |
| `logback-classic` | test | External artifact |
| `spring-test` | test | External artifact |

## Implementation and test entry points

- [src/main/java/org/dragonrider/emberledger](src/main/java/org/dragonrider/emberledger/AGENTS.md): Backend connection, constants, mapping, or integration types. Netflix Archaius dynamic-configuration integration, a polled source, and a property store built on the Commons Configuration adapter.

Test package guides: [src/test/java/org/dragonrider/emberledger](src/test/java/org/dragonrider/emberledger/AGENTS.md).

For code changes, inspect the existing module tests and backend fixtures first. From the project directory, the unit-test selection pattern is `mvn -pl dragon-rider-store-ember-ledger -am test -Dmaven.test.skip=false -DskipITs=true`; use `verify` with `-DskipITs=false` only when the integration setup is ready. These commands are unverified in this environment; see the parent guide for source-header side effects and snapshot build limitations.

## Immediate subdirectories

| Child guide | Responsibility | Original files below |
| --- | --- | ---: |
| [src/](src/AGENTS.md) | Maven source layout for dragon-rider-store-ember-ledger, separating production code/resources, test fixtures, and any local documentation/license assets. | 8 |

## Direct files

| File | Responsibility and useful details |
| --- | --- |
| [pom.xml](pom.xml) | Module Maven descriptor: coordinates, dependencies/scopes, and any build overrides. |
