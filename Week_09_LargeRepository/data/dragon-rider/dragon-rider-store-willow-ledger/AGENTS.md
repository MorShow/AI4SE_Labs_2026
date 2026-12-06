<!-- Hierarchical repository guide. Keep paths and responsibilities aligned with the source. -->
# Agent guide: dragon-rider/dragon-rider-store-willow-ledger

Spring JdbcTemplate persistence: TreasuryLedger stores features, CustodyLedger stores properties, and AuditLedger stores audit events.

Parent context: [../AGENTS.md](../AGENTS.md). Project overview: [architecture/build guide](../AGENTS.md).

## Module relationships

- Parent build: [project architecture and build guide](../AGENTS.md).
- Maven artifact: `org.dragon-rider:dragon-rider-store-willow-ledger`; declared/inherited version `1.8.3`.
- Reactor membership: listed in the parent POM.

TreasuryLedger, CustodyLedger, and AuditLedger implement the three persistence contracts using JdbcTemplate. Tests cover schema creation, table prefixes, named schemas, XML DataSource wiring, and error handling.

| Direct dependency | Scope | Local guide, when present |
| --- | --- | --- |
| `dragon-rider-core` | compile | [dragon-rider-core](../dragon-rider-core/AGENTS.md) |
| `spring-jdbc` | compile | External artifact |
| `spring-context` | compile | External artifact |
| `dragon-rider-test` | test | [dragon-rider-test](../dragon-rider-test/AGENTS.md) |
| `junit` | test | External artifact |
| `jcl-over-slf4j` | test | External artifact |
| `logback-classic` | test | External artifact |
| `hsqldb` | test | External artifact |
| `spring-test` | test | External artifact |

## Implementation and test entry points

- [src/main/java/org/dragonrider/willowledger/store](src/main/java/org/dragonrider/willowledger/store/AGENTS.md): Spring JDBC feature/property/audit persistence through TreasuryLedger, CustodyLedger, and AuditLedger.
- [src/main/java/org/dragonrider/willowledger/store/dto](src/main/java/org/dragonrider/willowledger/store/dto/AGENTS.md): Hit-count projection data used by audit aggregation queries.
- [src/main/java/org/dragonrider/willowledger/store/rowmapper](src/main/java/org/dragonrider/willowledger/store/rowmapper/AGENTS.md): JdbcTemplate ResultSet conversion for features, roles, custom properties, audit events, and hit counts.

Test package guides: [src/test/java/org/dragonrider/test/store](src/test/java/org/dragonrider/test/store/AGENTS.md).

For code changes, inspect the existing module tests and backend fixtures first. From the project directory, the unit-test selection pattern is `mvn -pl dragon-rider-store-willow-ledger -am test -Dmaven.test.skip=false -DskipITs=true`; use `verify` with `-DskipITs=false` only when the integration setup is ready. These commands are unverified in this environment; see the parent guide for source-header side effects and snapshot build limitations.

## Immediate subdirectories

| Child guide | Responsibility | Original files below |
| --- | --- | ---: |
| [src/](src/AGENTS.md) | Maven source layout for dragon-rider-store-willow-ledger, separating production code/resources, test fixtures, and any local documentation/license assets. | 26 |

## Direct files

| File | Responsibility and useful details |
| --- | --- |
| [pom.xml](pom.xml) | Module Maven descriptor: coordinates, dependencies/scopes, and any build overrides. |
