<!-- Hierarchical repository guide. Keep paths and responsibilities aligned with the source. -->
# Agent guide: dragon-rider/dragon-rider-store-goblin-vault

HBase connection and schema support, row mappers, and feature/property/audit storage adapters.

Parent context: [../AGENTS.md](../AGENTS.md). Project overview: [architecture/build guide](../AGENTS.md).

## Module relationships

- Parent build: [project architecture and build guide](../AGENTS.md).
- Maven artifact: `org.dragon-rider:dragon-rider-store-goblin-vault`; declared/inherited version `1.8.3`.
- Reactor membership: listed in the parent POM.

Read README.MD and GoblinVaultConstants for schema/table details. Mapper source includes NotImplementedException paths; inspect the operation needed rather than assuming every conversion is supported.

| Direct dependency | Scope | Local guide, when present |
| --- | --- | --- |
| `dragon-rider-core` | compile | [dragon-rider-core](../dragon-rider-core/AGENTS.md) |
| `dragon-rider-utils-json` | compile | [dragon-rider-utils-json](../dragon-rider-utils-json/AGENTS.md) |
| `hbase-client` | compile | External artifact |
| `dragon-rider-test` | test | [dragon-rider-test](../dragon-rider-test/AGENTS.md) |
| `junit` | test | External artifact |
| `jcl-over-slf4j` | test | External artifact |
| `logback-classic` | test | External artifact |

## Implementation and test entry points

- [src/main/java/org/dragonrider/goblinvault](src/main/java/org/dragonrider/goblinvault/AGENTS.md): Backend connection, constants, mapping, or integration types. HBase connection and schema support, row mappers, and feature/property/audit storage adapters.
- [src/main/java/org/dragonrider/goblinvault/mapper](src/main/java/org/dragonrider/goblinvault/mapper/AGENTS.md): Backend-specific feature/property/event conversion and document/row mapping. HBase connection and schema support, row mappers, and feature/property/audit storage adapters.
- [src/main/java/org/dragonrider/goblinvault/store](src/main/java/org/dragonrider/goblinvault/store/AGENTS.md): Persistence adapter implementations for this module. HBase connection and schema support, row mappers, and feature/property/audit storage adapters.

Test package guides: [src/test/java/org/dragonrider/goblinvault](src/test/java/org/dragonrider/goblinvault/AGENTS.md).

Module-level build plugins: `maven-compiler-plugin`. Parent plugins are inherited as described in the project guide.

For code changes, inspect the existing module tests and backend fixtures first. From the project directory, the unit-test selection pattern is `mvn -pl dragon-rider-store-goblin-vault -am test -Dmaven.test.skip=false -DskipITs=true`; use `verify` with `-DskipITs=false` only when the integration setup is ready. These commands are unverified in this environment; see the parent guide for source-header side effects and snapshot build limitations.

## Immediate subdirectories

| Child guide | Responsibility | Original files below |
| --- | --- | ---: |
| [src/](src/AGENTS.md) | Maven source layout for dragon-rider-store-goblin-vault, separating production code/resources, test fixtures, and any local documentation/license assets. | 13 |

## Direct files

| File | Responsibility and useful details |
| --- | --- |
| [pom.xml](pom.xml) | Module Maven descriptor: coordinates, dependencies/scopes, and any build overrides. |
| [README.MD](README.MD) | Existing module usage/examples; cross-check against local implementation and POM because some examples use transformed names or old versions. |
