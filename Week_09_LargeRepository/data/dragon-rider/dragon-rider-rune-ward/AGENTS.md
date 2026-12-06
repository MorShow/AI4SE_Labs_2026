<!-- Hierarchical repository guide. Keep paths and responsibilities aligned with the source. -->
# Agent guide: dragon-rider/dragon-rider-rune-ward

Spring AOP integration for feature-based method delegation, annotation injection, XML namespace parsing, and property placeholders.

Parent context: [../AGENTS.md](../AGENTS.md). Project overview: [architecture/build guide](../AGENTS.md).

## Module relationships

- Parent build: [project architecture and build guide](../AGENTS.md).
- Maven artifact: `org.dragon-rider:dragon-rider-rune-ward`; declared/inherited version `1.8.3`.
- Reactor membership: listed in the parent POM.

Changes to Flip/FeatureAdvisor may affect class-level, method-level, alternate-bean, context, CGLIB, stereotype, and no-annotation scenarios. Namespace parsers must stay aligned with springns-tags-1.4.xsd and META-INF registrations.

| Direct dependency | Scope | Local guide, when present |
| --- | --- | --- |
| `dragon-rider-core` | compile | [dragon-rider-core](../dragon-rider-core/AGENTS.md) |
| `slf4j-api` | compile | External artifact |
| `spring-context` | compile | External artifact |
| `spring-test` | test | External artifact |
| `dragon-rider-test` | test | [dragon-rider-test](../dragon-rider-test/AGENTS.md) |
| `spring-aspects` | test | External artifact |

## Implementation and test entry points

- [src/main/java/org/dragonrider/runeward](src/main/java/org/dragonrider/runeward/AGENTS.md): Flip annotation, feature advisor, auto-proxy creation, and execution-context location metadata for Spring AOP.
- [src/main/java/org/dragonrider/spring/autowire](src/main/java/org/dragonrider/spring/autowire/AGENTS.md): Feature/property injection annotations and the Spring BeanPostProcessor that resolves them.
- [src/main/java/org/dragonrider/spring/namespace](src/main/java/org/dragonrider/spring/namespace/AGENTS.md): Spring XML namespace handler, element constants, and bean/placeholder definition parsers.
- [src/main/java/org/dragonrider/spring/placeholder](src/main/java/org/dragonrider/spring/placeholder/AGENTS.md): Resolve Spring bean-definition placeholders from DragonRider properties.

Test package guides: [src/test/java/org/dragonrider/placeholder](src/test/java/org/dragonrider/placeholder/AGENTS.md), [src/test/java/org/dragonrider/runeward](src/test/java/org/dragonrider/runeward/AGENTS.md), [src/test/java/org/dragonrider/runeward/cglib](src/test/java/org/dragonrider/runeward/cglib/AGENTS.md), [src/test/java/org/dragonrider/runeward/tag](src/test/java/org/dragonrider/runeward/tag/AGENTS.md), [src/test/java/org/dragonrider/runeward/test/context](src/test/java/org/dragonrider/runeward/test/context/AGENTS.md), [src/test/java/org/dragonrider/runeward/test/exception](src/test/java/org/dragonrider/runeward/test/exception/AGENTS.md), [src/test/java/org/dragonrider/runeward/test/goodbye](src/test/java/org/dragonrider/runeward/test/goodbye/AGENTS.md), [src/test/java/org/dragonrider/runeward/test/greeting](src/test/java/org/dragonrider/runeward/test/greeting/AGENTS.md), [src/test/java/org/dragonrider/runeward/test/limit](src/test/java/org/dragonrider/runeward/test/limit/AGENTS.md), [src/test/java/org/dragonrider/runeward/test/noalterbean](src/test/java/org/dragonrider/runeward/test/noalterbean/AGENTS.md), [src/test/java/org/dragonrider/runeward/test/noannotation](src/test/java/org/dragonrider/runeward/test/noannotation/AGENTS.md), [src/test/java/org/dragonrider/runeward/test/service](src/test/java/org/dragonrider/runeward/test/service/AGENTS.md), [src/test/java/org/dragonrider/runeward/test/wholeclass](src/test/java/org/dragonrider/runeward/test/wholeclass/AGENTS.md).

For code changes, inspect the existing module tests and backend fixtures first. From the project directory, the unit-test selection pattern is `mvn -pl dragon-rider-rune-ward -am test -Dmaven.test.skip=false -DskipITs=true`; use `verify` with `-DskipITs=false` only when the integration setup is ready. These commands are unverified in this environment; see the parent guide for source-header side effects and snapshot build limitations.

## Immediate subdirectories

| Child guide | Responsibility | Original files below |
| --- | --- | ---: |
| [src/](src/AGENTS.md) | Maven source layout for dragon-rider-rune-ward, separating production code/resources, test fixtures, and any local documentation/license assets. | 76 |

## Direct files

| File | Responsibility and useful details |
| --- | --- |
| [.gitignore](.gitignore) | Module-local ignore patterns for generated/build or IDE files. |
| [pom.xml](pom.xml) | Module Maven descriptor: coordinates, dependencies/scopes, and any build overrides. |
