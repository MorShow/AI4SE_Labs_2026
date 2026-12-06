<!-- Hierarchical repository guide. Keep paths and responsibilities aligned with the source. -->
# Agent guide: dragon-rider/dragon-rider-store-spring-sky-charter

Spring Cloud Config integration skeleton with bootstrap metadata; implementation classes are absent and this directory is outside the parent reactor.

Parent context: [../AGENTS.md](../AGENTS.md). Project overview: [architecture/build guide](../AGENTS.md).

## Module relationships

- Parent build: [project architecture and build guide](../AGENTS.md).
- Maven artifact: `org.dragon-rider:dragon-rider-store-spring-sky-charter`; declared/inherited version `1.6.6-SNAPSHOT`.
- Reactor membership: not listed in the parent POM; a parent reactor build does not include this directory.

Not listed in ../pom.xml modules. spring.factories names a DragonRiderBootstrapConfiguration class that is absent; the referenced dragon-rider-spring-boot-starter is also absent from this tree. Do not describe this skeleton as a working starter.

| Direct dependency | Scope | Local guide, when present |
| --- | --- | --- |
| `dragon-rider-spring-boot-starter` | compile | External artifact |
| `dragon-rider-utils-json` | compile | [dragon-rider-utils-json](../dragon-rider-utils-json/AGENTS.md) |
| `spring-cloud-config-server` | compile | External artifact |
| `junit` | test | External artifact |
| `commons-logging` | compile | External artifact |
| `dragon-rider-test` | test | [dragon-rider-test](../dragon-rider-test/AGENTS.md) |
| `jcl-over-slf4j` | test | External artifact |
| `logback-classic` | test | External artifact |
| `spring-test` | test | External artifact |

## Implementation and test entry points

No production Java type declarations are supplied in this module.

No Java test files are supplied in this module. Test resources or empty test directories may still be present.

For code changes, inspect the existing module tests and backend fixtures first. A `-pl` command against the parent cannot select this directory until reactor membership changes. Resolve the absent bootstrap/starter dependencies before attempting a standalone build.

## Immediate subdirectories

| Child guide | Responsibility | Original files below |
| --- | --- | ---: |
| [src/](src/AGENTS.md) | Maven source layout for dragon-rider-store-spring-sky-charter, separating production code/resources, test fixtures, and any local documentation/license assets. | 3 |

## Direct files

| File | Responsibility and useful details |
| --- | --- |
| [.springBeans](.springBeans) | Spring IDE metadata for bean configuration files. |
| [pom.xml](pom.xml) | Module Maven descriptor: coordinates, dependencies/scopes, and any build overrides. |
