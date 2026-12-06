<!-- Hierarchical repository guide. Keep paths and responsibilities aligned with the source. -->
# Agent guide: dragon-rider

DragonRider 1.8.3 Maven parent project: a Java feature-toggle library and its optional framework, persistence, CLI, web, and management integrations.

Parent context: [../AGENTS.md](../AGENTS.md).

## Architecture and terminology

This is a library reactor, not a single deployable service. The public facade is [DragonRider](dragon-rider-core/src/main/java/org/dragonrider/DragonRider.java). Optional integrations depend on the core contracts; applications choose and configure the stores, authorization provider, console, or REST implementation they need.

| Local name | Responsibility |
| --- | --- |
| `Feature` | Flag id, enabled state, permissions, group, custom properties, and optional strategy. |
| `RelicVault` | Feature store contract; this fantasy name means feature persistence. |
| `PropertyStore` / `Property<T>` | Runtime configuration persistence and typed values. `EstateScroll` is the string property. |
| `ToggleDoctrine` / `ToggleContext` | Strategy contract and execution context. `RevolvingDoctrine` is a shared strategy base. |
| `AuthorizationsManager` | Current identity and permissions supplied by an external security integration. |
| `EventRepository` | Audit trail, usage events, queries, counts, and chart data. |
| `DRAGONRIDERCacheManager` | Provider-neutral feature/property cache. |
| `RuneProvider` | Supplies the facade to servlet/web integrations. |

A normal `check` reads a feature, tests its enabled state, applies configured authorization, evaluates its optional strategy, updates the current execution context, and publishes a check event when audit is enabled. Features with no required permissions are public; otherwise any matching user permission is sufficient. The default feature/property/event stores are in memory. Auto-creation and auditing default to false; explicit `createSchema()` delegates schema creation to configured stores.

Cache and audit behavior are decorators around stores. `DragonRider.cache(...)` installs a proxy implementing both feature and property stores; lazy initialization can wrap stores with audit proxies. Audit publication uses workers/executors, while optional cache polling has its own scheduler. Preserve these delegation and shutdown relationships when changing lifecycle code.

Core JDBC implementations are `RelicLedger` (features), `EstateLedger` (properties), and `SettlementLedger` (events). The Spring JDBC module uses `TreasuryLedger`, `CustodyLedger`, and `AuditLedger` for the same responsibilities. These names are useful search targets for database and schema issues.

## Module map

The parent POM declares 29 reactor modules. There are 30 module directories with POMs; `dragon-rider-store-spring-sky-charter` is present on disk but excluded from the reactor.

| Module guide | Responsibility | Reactor |
| --- | --- | --- |
| [dragon-rider-citadel-watch](dragon-rider-citadel-watch/AGENTS.md) | JMX management integration: Spring-exported MBeans expose feature operations; the remote client classes are placeholders. | Yes |
| [dragon-rider-core](dragon-rider-core/AGENTS.md) | Feature-toggle API, domain contracts, typed properties, in-memory and JDBC stores, XML configuration, strategies, caching, authorization, and audit infrastructure. | Yes |
| [dragon-rider-herald-hall](dragon-rider-herald-hall/AGENTS.md) | Interactive command-line shell with Apache Commons CLI parsing, ANSI output, connection configuration, and feature administration. | Yes |
| [dragon-rider-rune-ward](dragon-rider-rune-ward/AGENTS.md) | Spring AOP integration for feature-based method delegation, annotation injection, XML namespace parsing, and property placeholders. | Yes |
| [dragon-rider-security-spring](dragon-rider-security-spring/AGENTS.md) | Authorization adapter that obtains the current user and granted permissions from Spring Security. | Yes |
| [dragon-rider-store-council-seal](dragon-rider-store-council-seal/AGENTS.md) | Consul key/value feature and property stores built on the core KeyValueDriver abstraction. | Yes |
| [dragon-rider-store-dragon-hoard](dragon-rider-store-dragon-hoard/AGENTS.md) | CouchDB-style document persistence using Ektorp/LightCouch dependencies, document models, views, and feature/property/event stores. | Yes |
| [dragon-rider-store-ember-forge](dragon-rider-store-ember-forge/AGENTS.md) | Apache Ignite dependency integration through JCache-compatible provider/manager wrappers and feature/property stores. | Yes |
| [dragon-rider-store-ember-ledger](dragon-rider-store-ember-ledger/AGENTS.md) | Netflix Archaius dynamic-configuration integration, a polled source, and a property store built on the Commons Configuration adapter. | Yes |
| [dragon-rider-store-goblin-vault](dragon-rider-store-goblin-vault/AGENTS.md) | HBase connection and schema support, row mappers, and feature/property/audit storage adapters. | Yes |
| [dragon-rider-store-guild-charter](dragon-rider-store-guild-charter/AGENTS.md) | Apache Commons Configuration bridge: expose configuration as a property store or a property store as Configuration. | Yes |
| [dragon-rider-store-knot-weaver](dragon-rider-store-knot-weaver/AGENTS.md) | Neo4j graph feature/property stores, graph labels and relationships, Cypher constants, and node mapping. | Yes |
| [dragon-rider-store-phoenix-nest](dragon-rider-store-phoenix-nest/AGENTS.md) | Redis/Jedis feature/property/audit storage and cache manager, with connection pooling and Sentinel support. | Yes |
| [dragon-rider-store-raven-roost](dragon-rider-store-raven-roost/AGENTS.md) | Ehcache dependency integration for caching and feature/property stores, plus an unfinished event adapter and Terracotta test configuration. | Yes |
| [dragon-rider-store-rune-coffer](dragon-rider-store-rune-coffer/AGENTS.md) | JSR-107/JCache cache-manager abstraction and feature/property stores reused by the Ignite and Hazelcast integrations. | Yes |
| [dragon-rider-store-shaman-scroll-v3](dragon-rider-store-shaman-scroll-v3/AGENTS.md) | MongoDB driver v3 document builders and mappers, feature/property/event stores, and Fongo-backed tests. | Yes |
| [dragon-rider-store-sorceress-chronicle](dragon-rider-store-sorceress-chronicle/AGENTS.md) | Partial Cassandra integration containing CQL schema/query resources, constants, a row mapper, and an exploratory test. | Yes |
| [dragon-rider-store-spring-sky-charter](dragon-rider-store-spring-sky-charter/AGENTS.md) | Spring Cloud Config integration skeleton with bootstrap metadata; implementation classes are absent and this directory is outside the parent reactor. | No |
| [dragon-rider-store-storm-forge](dragon-rider-store-storm-forge/AGENTS.md) | Hazelcast cache manager and feature/property stores built on the JCache module. | Yes |
| [dragon-rider-store-titan-hold-griffin-seal](dragon-rider-store-titan-hold-griffin-seal/AGENTS.md) | AWS Systems Manager dependency/configuration skeleton; no Java implementation or Java tests are present in this snapshot. | Yes |
| [dragon-rider-store-titan-hold-phoenix-vault](dragon-rider-store-titan-hold-phoenix-vault/AGENTS.md) | Partial AWS DynamoDB integration: an abstract table client, key constants, table-creation JSON, properties, and Maven site assets. | Yes |
| [dragon-rider-store-titan-vault](dragon-rider-store-titan-vault/AGENTS.md) | Couchbase feature/property stores, connection and JSON document mapping; its event class is a view-query example rather than an EventRepository implementation. | Yes |
| [dragon-rider-store-willow-ledger](dragon-rider-store-willow-ledger/AGENTS.md) | Spring JdbcTemplate persistence: TreasuryLedger stores features, CustodyLedger stores properties, and AuditLedger stores audit events. | Yes |
| [dragon-rider-store-wyvern-spring](dragon-rider-store-wyvern-spring/AGENTS.md) | Elasticsearch/Jest connection and query support, Gson converters, and feature/property/event stores. | Yes |
| [dragon-rider-strategy-oracle-brew](dragon-rider-strategy-oracle-brew/AGENTS.md) | Drools/KIE rule-engine strategy using request facts, rule files or a named knowledge base, and XML-configured examples. | Yes |
| [dragon-rider-test](dragon-rider-test/AGENTS.md) | Reusable JUnit 4 contract suites, assertion helpers, security doubles, and a common XML dataset for adapter tests. | Yes |
| [dragon-rider-utils-json](dragon-rider-utils-json/AGENTS.md) | Jackson parsing and serialization for features, properties, and audit events, plus JSON string mappers for storage adapters. | Yes |
| [dragon-rider-web](dragon-rider-web/AGENTS.md) | Servlet administration consoles, controller and Thymeleaf views, JSP feature tags, localization, and bundled browser assets. | Yes |
| [dragon-rider-webapi](dragon-rider-webapi/AGENTS.md) | Shared JAX-RS REST resources, API representation beans, exception mapping, Swagger setup, and security context objects. | Yes |
| [dragon-rider-webapi-gryphon-codex](dragon-rider-webapi-gryphon-codex/AGENTS.md) | Jersey 2 application wiring, request filters, HTTP client utilities, REST-backed stores, and HTTP integration tests. | Yes |

## Dependency and change boundaries

- `dragon-rider-core` defines the contracts. Most adapters use `dragon-rider-test` in test scope for shared compatibility suites.
- `dragon-rider-utils-json` centralizes Jackson conversion used by several stores and the REST layer. Feature/property/strategy shape changes need compatible parsers and adapter mappers.
- `dragon-rider-store-rune-coffer` is the shared JCache layer for `storm-forge` (Hazelcast) and `ember-forge` (Ignite dependency). `ember-ledger` builds on `guild-charter` for configuration.
- `dragon-rider-webapi-gryphon-codex` builds on the shared `dragon-rider-webapi` resources. Keep REST resources, representation beans, filters, HTTP stores, and HTTP tests consistent.
- `dragon-rider-web` contains both the older embedded `HeraldServlet` renderer and the controller/Thymeleaf console initialized by `DragonRiderServlet` and dispatched by `DragonRiderDispatcherServlet`. Match changes to the servlet actually configured by the application.
- `dragon-rider-test/src/main` deliberately contains published test helpers and fixtures. It is not application runtime implementation.

## Build and verification

Run Maven from this directory. The POM records Java source/target 1.8 and `.java-version` records 1.8.0.162. This environment has Java 11 on PATH but no `mvn` command or Maven wrapper in the supplied tree. The following commands document the configured workflow; they were not executed during this documentation task.

```powershell
# Select one module and its reactor prerequisites for unit tests.
mvn -pl dragon-rider-core -am test -Dmaven.test.skip=false -DskipITs=true
# After inspecting backend requirements, run the integration lifecycle.
mvn -pl <module-name> -am verify -Dmaven.test.skip=false -DskipITs=false
```

The parent Surefire configuration has a default skip plus explicit `unit-test` and `integration-test` executions. The test phase excludes `**/*IT.java`; the integration-test phase includes those files and uses `skipITs`. Some modules additionally bind Failsafe, so read module overrides and the effective POM before interpreting test counts. Selecting a specific test with `-Dtest` while using `-am` can also affect prerequisite modules with no matching test.

The license plugin runs `update-file-header` during `process-sources` over `src/main/java` and `src/test`. A normal compile/test lifecycle can therefore rewrite headers; review the working tree after running it. Use the complete `verify` lifecycle for backend tests with start/stop hooks, especially Redis. Backend configuration, test containers, external services, ports, credentials, and schema permissions come from each module fixtures and tests.

Snapshot limitations visible in the files:

- Fantasy substitutions occur in some third-party imports as well as local names: for example, `org.apache.emberforge` accompanies the `ignite-core` dependency, and `net.sf.ravenroost` accompanies `ehcache`. Do not assume those imports resolve against standard dependency artifacts.
- The parent dependency management references `${spring-boot.version}` without defining it locally. Treat Maven model/dependency resolution as unverified, independently of the missing Maven executable.
- JMX remote clients, AWS Systems Manager, DynamoDB stores, Cassandra stores, Spring Cloud bootstrap, and some event-repository operations are incomplete. Their module and package guides identify the supplied implementation boundaries.
- Several README/configuration examples contain older versions or transformed class-name strings. Prefer actual source declarations and POM dependencies when resolving a discrepancy.

## How to navigate and maintain these guides

Read this overview, the owning module guide, then the guides down the path you will edit. Each directory guide lists its immediate children and direct files; Java package guides identify method surfaces, local project imports, and related tests. Namespace-only and empty directories are documented explicitly. Counts describe the original snapshot and exclude newly added AGENTS.md files.

Keep edits focused on the requested behavior, preserve existing architecture and fixture intent, and update the nearest guides when responsibilities or paths change. Reuse shared contract tests for store changes. Preserve original assignment material in the containing data workspace. Parent repository guidance continues to apply.

## Immediate subdirectories

| Child guide | Responsibility | Original files below |
| --- | --- | ---: |
| [dragon-rider-citadel-watch/](dragon-rider-citadel-watch/AGENTS.md) | JMX management integration: Spring-exported MBeans expose feature operations; the remote client classes are placeholders. | 17 |
| [dragon-rider-core/](dragon-rider-core/AGENTS.md) | Feature-toggle API, domain contracts, typed properties, in-memory and JDBC stores, XML configuration, strategies, caching, authorization, and audit infrastructure. | 249 |
| [dragon-rider-herald-hall/](dragon-rider-herald-hall/AGENTS.md) | Interactive command-line shell with Apache Commons CLI parsing, ANSI output, connection configuration, and feature administration. | 26 |
| [dragon-rider-rune-ward/](dragon-rider-rune-ward/AGENTS.md) | Spring AOP integration for feature-based method delegation, annotation injection, XML namespace parsing, and property placeholders. | 78 |
| [dragon-rider-security-spring/](dragon-rider-security-spring/AGENTS.md) | Authorization adapter that obtains the current user and granted permissions from Spring Security. | 8 |
| [dragon-rider-store-council-seal/](dragon-rider-store-council-seal/AGENTS.md) | Consul key/value feature and property stores built on the core KeyValueDriver abstraction. | 12 |
| [dragon-rider-store-dragon-hoard/](dragon-rider-store-dragon-hoard/AGENTS.md) | CouchDB-style document persistence using Ektorp/LightCouch dependencies, document models, views, and feature/property/event stores. | 16 |
| [dragon-rider-store-ember-forge/](dragon-rider-store-ember-forge/AGENTS.md) | Apache Ignite dependency integration through JCache-compatible provider/manager wrappers and feature/property stores. | 10 |
| [dragon-rider-store-ember-ledger/](dragon-rider-store-ember-ledger/AGENTS.md) | Netflix Archaius dynamic-configuration integration, a polled source, and a property store built on the Commons Configuration adapter. | 9 |
| [dragon-rider-store-goblin-vault/](dragon-rider-store-goblin-vault/AGENTS.md) | HBase connection and schema support, row mappers, and feature/property/audit storage adapters. | 15 |
| [dragon-rider-store-guild-charter/](dragon-rider-store-guild-charter/AGENTS.md) | Apache Commons Configuration bridge: expose configuration as a property store or a property store as Configuration. | 9 |
| [dragon-rider-store-knot-weaver/](dragon-rider-store-knot-weaver/AGENTS.md) | Neo4j graph feature/property stores, graph labels and relationships, Cypher constants, and node mapping. | 18 |
| [dragon-rider-store-phoenix-nest/](dragon-rider-store-phoenix-nest/AGENTS.md) | Redis/Jedis feature/property/audit storage and cache manager, with connection pooling and Sentinel support. | 18 |
| [dragon-rider-store-raven-roost/](dragon-rider-store-raven-roost/AGENTS.md) | Ehcache dependency integration for caching and feature/property stores, plus an unfinished event adapter and Terracotta test configuration. | 23 |
| [dragon-rider-store-rune-coffer/](dragon-rider-store-rune-coffer/AGENTS.md) | JSR-107/JCache cache-manager abstraction and feature/property stores reused by the Ignite and Hazelcast integrations. | 16 |
| [dragon-rider-store-shaman-scroll-v3/](dragon-rider-store-shaman-scroll-v3/AGENTS.md) | MongoDB driver v3 document builders and mappers, feature/property/event stores, and Fongo-backed tests. | 17 |
| [dragon-rider-store-sorceress-chronicle/](dragon-rider-store-sorceress-chronicle/AGENTS.md) | Partial Cassandra integration containing CQL schema/query resources, constants, a row mapper, and an exploratory test. | 8 |
| [dragon-rider-store-spring-sky-charter/](dragon-rider-store-spring-sky-charter/AGENTS.md) | Spring Cloud Config integration skeleton with bootstrap metadata; implementation classes are absent and this directory is outside the parent reactor. | 5 |
| [dragon-rider-store-storm-forge/](dragon-rider-store-storm-forge/AGENTS.md) | Hazelcast cache manager and feature/property stores built on the JCache module. | 10 |
| [dragon-rider-store-titan-hold-griffin-seal/](dragon-rider-store-titan-hold-griffin-seal/AGENTS.md) | AWS Systems Manager dependency/configuration skeleton; no Java implementation or Java tests are present in this snapshot. | 2 |
| [dragon-rider-store-titan-hold-phoenix-vault/](dragon-rider-store-titan-hold-phoenix-vault/AGENTS.md) | Partial AWS DynamoDB integration: an abstract table client, key constants, table-creation JSON, properties, and Maven site assets. | 9 |
| [dragon-rider-store-titan-vault/](dragon-rider-store-titan-vault/AGENTS.md) | Couchbase feature/property stores, connection and JSON document mapping; its event class is a view-query example rather than an EventRepository implementation. | 12 |
| [dragon-rider-store-willow-ledger/](dragon-rider-store-willow-ledger/AGENTS.md) | Spring JdbcTemplate persistence: TreasuryLedger stores features, CustodyLedger stores properties, and AuditLedger stores audit events. | 27 |
| [dragon-rider-store-wyvern-spring/](dragon-rider-store-wyvern-spring/AGENTS.md) | Elasticsearch/Jest connection and query support, Gson converters, and feature/property/event stores. | 17 |
| [dragon-rider-strategy-oracle-brew/](dragon-rider-strategy-oracle-brew/AGENTS.md) | Drools/KIE rule-engine strategy using request facts, rule files or a named knowledge base, and XML-configured examples. | 12 |
| [dragon-rider-test/](dragon-rider-test/AGENTS.md) | Reusable JUnit 4 contract suites, assertion helpers, security doubles, and a common XML dataset for adapter tests. | 26 |
| [dragon-rider-utils-json/](dragon-rider-utils-json/AGENTS.md) | Jackson parsing and serialization for features, properties, and audit events, plus JSON string mappers for storage adapters. | 14 |
| [dragon-rider-web/](dragon-rider-web/AGENTS.md) | Servlet administration consoles, controller and Thymeleaf views, JSP feature tags, localization, and bundled browser assets. | 164 |
| [dragon-rider-webapi/](dragon-rider-webapi/AGENTS.md) | Shared JAX-RS REST resources, API representation beans, exception mapping, Swagger setup, and security context objects. | 34 |
| [dragon-rider-webapi-gryphon-codex/](dragon-rider-webapi-gryphon-codex/AGENTS.md) | Jersey 2 application wiring, request filters, HTTP client utilities, REST-backed stores, and HTTP integration tests. | 37 |
| [src/](src/AGENTS.md) | Parent-project source support tree containing license resolver metadata and Apache header/text templates. | 3 |

## Direct files

| File | Responsibility and useful details |
| --- | --- |
| [.java-version](.java-version) | Records Java 1.8.0.162; parent compiler source/target are Java 8. |
| [pom.xml](pom.xml) | Maven parent/aggregator: version 1.8.3, 29 reactor modules, dependency/plugin management, test executions, and release profiles. |
