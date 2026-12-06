<!-- Hierarchical repository guide. Keep paths and responsibilities aligned with the source. -->
# Agent guide: dragon-rider/dragon-rider-core

Feature-toggle API, domain contracts, typed properties, in-memory and JDBC stores, XML configuration, strategies, caching, authorization, and audit infrastructure.

Parent context: [../AGENTS.md](../AGENTS.md). Project overview: [architecture/build guide](../AGENTS.md).

## Module relationships

- Parent build: [project architecture and build guide](../AGENTS.md).
- Maven artifact: `org.dragon-rider:dragon-rider-core`; declared/inherited version `1.8.3`.
- Reactor membership: listed in the parent POM.

Start at DragonRider.check, then the core contracts. Core JDBC implementations are RelicLedger, EstateLedger, and SettlementLedger. Adapter contract suites also live in dragon-rider-test; core has its own test support as well.

| Direct dependency | Scope | Local guide, when present |
| --- | --- | --- |
| `junit` | test | External artifact |
| `hsqldb` | test | External artifact |
| `commons-dbcp` | test | External artifact |
| `mockito-all` | test | External artifact |
| `spring-jdbc` | test | External artifact |
| `jackson-databind` | test | External artifact |

## Implementation and test entry points

- [src/main/java/org/dragonrider](src/main/java/org/dragonrider/AGENTS.md): Public DragonRider facade and the package map for the feature-toggle engine.
- [src/main/java/org/dragonrider/audit](src/main/java/org/dragonrider/audit/AGENTS.md): Audit event model, query filters, counters, asynchronous publisher/worker lifecycle, thread naming, and rejection handling.
- [src/main/java/org/dragonrider/audit/chart](src/main/java/org/dragonrider/audit/chart/AGENTS.md): Chart representation objects for bar, pie, and time-series monitoring results.
- [src/main/java/org/dragonrider/audit/proxy](src/main/java/org/dragonrider/audit/proxy/AGENTS.md): Feature/property store decorators that publish audit events around delegated operations.
- [src/main/java/org/dragonrider/audit/repository](src/main/java/org/dragonrider/audit/repository/AGENTS.md): Audit repository contract, shared chart aggregation, in-memory storage, and SettlementLedger JDBC persistence.
- [src/main/java/org/dragonrider/cache](src/main/java/org/dragonrider/cache/AGENTS.md): Feature/property caching contract, in-memory TTL entries, a dual-store proxy, and optional store-to-cache polling.
- [src/main/java/org/dragonrider/conf](src/main/java/org/dragonrider/conf/AGENTS.md): XML configuration parsing/export, parsed feature/property containers, and parser error handling.
- [src/main/java/org/dragonrider/core](src/main/java/org/dragonrider/core/AGENTS.md): Feature domain model and extension contracts: RelicVault persistence, ToggleDoctrine evaluation, and ToggleContext execution data.
- [src/main/java/org/dragonrider/exception](src/main/java/org/dragonrider/exception/AGENTS.md): Domain exceptions for missing or duplicate features/properties/groups, invalid property types, and persistence/audit access failures.
- [src/main/java/org/dragonrider/mapper](src/main/java/org/dragonrider/mapper/AGENTS.md): Generic storage conversion contracts specialized for features, properties, and events.
- [src/main/java/org/dragonrider/property](src/main/java/org/dragonrider/property/AGENTS.md): Typed runtime properties, validation/fixed-value metadata, scalar conversions, and the EstateScroll string property.
- [src/main/java/org/dragonrider/property/multi](src/main/java/org/dragonrider/property/multi/AGENTS.md): Abstract collection-valued properties implementing list, set, map, and shared multivalue behavior.
- [src/main/java/org/dragonrider/property/store](src/main/java/org/dragonrider/property/store/AGENTS.md): PropertyStore CRUD contract and abstract, in-memory, and EstateLedger JDBC implementations with ResultSet mapping.
- [src/main/java/org/dragonrider/property/util](src/main/java/org/dragonrider/property/util/AGENTS.md): Property construction from type/name/value and an intermediate JSON property representation.
- [src/main/java/org/dragonrider/security](src/main/java/org/dragonrider/security/AGENTS.md): Authorization extension contract and shared serialization support; concrete Spring Security integration is a separate module.
- [src/main/java/org/dragonrider/store](src/main/java/org/dragonrider/store/AGENTS.md): Abstract/in-memory feature stores, RelicLedger JDBC persistence, JDBC query/schema constants, and feature/event row conversion.
- [src/main/java/org/dragonrider/store/kv](src/main/java/org/dragonrider/store/kv/AGENTS.md): Reusable key/value driver and feature/property/event adapters. The event adapter has placeholder query/aggregation methods.
- [src/main/java/org/dragonrider/strategy](src/main/java/org/dragonrider/strategy/AGENTS.md): Built-in client/server filtering, allow/deny lists, weighted selection, dark launch, and the shared RevolvingDoctrine strategy base class.
- [src/main/java/org/dragonrider/strategy/el](src/main/java/org/dragonrider/strategy/el/AGENTS.md): Boolean feature-expression strategy, expression tree nodes/operators, and parsing.
- [src/main/java/org/dragonrider/strategy/time](src/main/java/org/dragonrider/strategy/time/AGENTS.md): Release-date and office-hour strategies with hour interval representation.
- [src/main/java/org/dragonrider/utils](src/main/java/org/dragonrider/utils/AGENTS.md): Shared argument validation, I/O, JDBC, JSON, reflection mapping, time, optional-value, and Java constants source-generation helpers.
- [src/main/java/org/dragonrider/web](src/main/java/org/dragonrider/web/AGENTS.md): Framework-neutral web API configuration, its builder, route/configuration constants, and the RuneProvider facade-supplier contract.

Test package guides: [src/test/java/org/dragonrider/lab](src/test/java/org/dragonrider/lab/AGENTS.md), [src/test/java/org/dragonrider/test](src/test/java/org/dragonrider/test/AGENTS.md), [src/test/java/org/dragonrider/test/audit](src/test/java/org/dragonrider/test/audit/AGENTS.md), [src/test/java/org/dragonrider/test/cache](src/test/java/org/dragonrider/test/cache/AGENTS.md), [src/test/java/org/dragonrider/test/parser](src/test/java/org/dragonrider/test/parser/AGENTS.md), [src/test/java/org/dragonrider/test/property](src/test/java/org/dragonrider/test/property/AGENTS.md), [src/test/java/org/dragonrider/test/security](src/test/java/org/dragonrider/test/security/AGENTS.md), [src/test/java/org/dragonrider/test/store](src/test/java/org/dragonrider/test/store/AGENTS.md), [src/test/java/org/dragonrider/test/strategy](src/test/java/org/dragonrider/test/strategy/AGENTS.md), [src/test/java/org/dragonrider/test/strategy/el](src/test/java/org/dragonrider/test/strategy/el/AGENTS.md), [src/test/java/org/dragonrider/test/utils](src/test/java/org/dragonrider/test/utils/AGENTS.md), [src/test/java/org/dragonrider/test/web](src/test/java/org/dragonrider/test/web/AGENTS.md).

For code changes, inspect the existing module tests and backend fixtures first. From the project directory, the unit-test selection pattern is `mvn -pl dragon-rider-core -am test -Dmaven.test.skip=false -DskipITs=true`; use `verify` with `-DskipITs=false` only when the integration setup is ready. These commands are unverified in this environment; see the parent guide for source-header side effects and snapshot build limitations.

## Immediate subdirectories

| Child guide | Responsibility | Original files below |
| --- | --- | ---: |
| [src/](src/AGENTS.md) | Maven source layout for dragon-rider-core, separating production code/resources, test fixtures, and any local documentation/license assets. | 247 |

## Direct files

| File | Responsibility and useful details |
| --- | --- |
| [.gitignore](.gitignore) | Module-local ignore patterns for generated/build or IDE files. |
| [pom.xml](pom.xml) | Module Maven descriptor: coordinates, dependencies/scopes, and any build overrides. |
