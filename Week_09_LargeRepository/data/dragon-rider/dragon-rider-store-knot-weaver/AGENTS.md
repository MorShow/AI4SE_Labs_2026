<!-- Hierarchical repository guide. Keep paths and responsibilities aligned with the source. -->
# Agent guide: dragon-rider/dragon-rider-store-knot-weaver

Neo4j graph feature/property stores, graph labels and relationships, Cypher constants, and node mapping.

Parent context: [../AGENTS.md](../AGENTS.md). Project overview: [architecture/build guide](../AGENTS.md).

## Module relationships

- Parent build: [project architecture and build guide](../AGENTS.md).
- Maven artifact: `org.dragon-rider:dragon-rider-store-knot-weaver`; declared/inherited version `1.8.3`.
- Reactor membership: listed in the parent POM.

Keep graph labels, relationship names, mapper behavior, and query constants consistent. README.md contains Cypher examples. The module also binds Failsafe integration-test/verify goals.

| Direct dependency | Scope | Local guide, when present |
| --- | --- | --- |
| `dragon-rider-core` | compile | [dragon-rider-core](../dragon-rider-core/AGENTS.md) |
| `dragon-rider-utils-json` | compile | [dragon-rider-utils-json](../dragon-rider-utils-json/AGENTS.md) |
| `neo4j` | compile | External artifact |
| `neo4j-io` | test | External artifact |
| `neo4j-kernel` | test | External artifact |
| `spring-test` | test | External artifact |
| `hamcrest-all` | test | External artifact |
| `dragon-rider-test` | test | [dragon-rider-test](../dragon-rider-test/AGENTS.md) |
| `junit` | test | External artifact |
| `mockito-all` | test | External artifact |
| `jcl-over-slf4j` | test | External artifact |
| `logback-classic` | test | External artifact |

## Implementation and test entry points

- [src/main/java/org/dragonrider/knotweaver](src/main/java/org/dragonrider/knotweaver/AGENTS.md): Backend connection, constants, mapping, or integration types. Neo4j graph feature/property stores, graph labels and relationships, Cypher constants, and node mapping.
- [src/main/java/org/dragonrider/knotweaver/mapper](src/main/java/org/dragonrider/knotweaver/mapper/AGENTS.md): Backend-specific feature/property/event conversion and document/row mapping. Neo4j graph feature/property stores, graph labels and relationships, Cypher constants, and node mapping.
- [src/main/java/org/dragonrider/knotweaver/store](src/main/java/org/dragonrider/knotweaver/store/AGENTS.md): Persistence adapter implementations for this module. Neo4j graph feature/property stores, graph labels and relationships, Cypher constants, and node mapping.

Test package guides: [src/test/java/org/dragonrider/knotweaver](src/test/java/org/dragonrider/knotweaver/AGENTS.md).

Module-level build plugins: `maven-compiler-plugin`, `maven-failsafe-plugin`. Parent plugins are inherited as described in the project guide.

For code changes, inspect the existing module tests and backend fixtures first. From the project directory, the unit-test selection pattern is `mvn -pl dragon-rider-store-knot-weaver -am test -Dmaven.test.skip=false -DskipITs=true`; use `verify` with `-DskipITs=false` only when the integration setup is ready. These commands are unverified in this environment; see the parent guide for source-header side effects and snapshot build limitations.

## Immediate subdirectories

| Child guide | Responsibility | Original files below |
| --- | --- | ---: |
| [src/](src/AGENTS.md) | Maven source layout for dragon-rider-store-knot-weaver, separating production code/resources, test fixtures, and any local documentation/license assets. | 16 |

## Direct files

| File | Responsibility and useful details |
| --- | --- |
| [pom.xml](pom.xml) | Module Maven descriptor: coordinates, dependencies/scopes, and any build overrides. |
| [README.md](README.md) | Existing module usage/examples; cross-check against local implementation and POM because some examples use transformed names or old versions. |
