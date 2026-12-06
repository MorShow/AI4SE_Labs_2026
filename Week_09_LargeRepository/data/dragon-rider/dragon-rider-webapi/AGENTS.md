<!-- Hierarchical repository guide. Keep paths and responsibilities aligned with the source. -->
# Agent guide: dragon-rider/dragon-rider-webapi

Shared JAX-RS REST resources, API representation beans, exception mapping, Swagger setup, and security context objects.

Parent context: [../AGENTS.md](../AGENTS.md). Project overview: [architecture/build guide](../AGENTS.md).

## Module relationships

- Parent build: [project architecture and build guide](../AGENTS.md).
- Maven artifact: `org.dragon-rider:dragon-rider-webapi`; declared/inherited version `1.8.3`.
- Reactor membership: listed in the parent POM.

Resource URLs start at /dragonrider; feature operations use /store/features, properties use /propertyStore/properties, and monitoring uses /monitoring. Keep HTTP status, representation beans, and the Jersey module tests aligned.

| Direct dependency | Scope | Local guide, when present |
| --- | --- | --- |
| `dragon-rider-core` | compile | [dragon-rider-core](../dragon-rider-core/AGENTS.md) |
| `jsr311-api` | compile | External artifact |
| `swagger-annotations` | compile | External artifact |
| `swagger-jaxrs` | compile | External artifact |
| `jackson-annotations` | compile | External artifact |
| `jsr250-api` | compile | External artifact |
| `dragon-rider-utils-json` | compile | [dragon-rider-utils-json](../dragon-rider-utils-json/AGENTS.md) |
| `junit` | test | External artifact |

## Implementation and test entry points

- [src/main/java/org/dragonrider/web/api](src/main/java/org/dragonrider/web/api/AGENTS.md): Shared Jackson provider and Swagger configuration for REST API implementations.
- [src/main/java/org/dragonrider/web/api/resources](src/main/java/org/dragonrider/web/api/resources/AGENTS.md): Runtime classpath resources for dragon-rider-webapi.
- [src/main/java/org/dragonrider/web/api/resources/domain](src/main/java/org/dragonrider/web/api/resources/domain/AGENTS.md): Runtime classpath resources for dragon-rider-webapi.
- [src/main/java/org/dragonrider/web/api/security](src/main/java/org/dragonrider/web/api/security/AGENTS.md): JAX-RS security context implementation and its thread-local holder.

No Java test files are supplied in this module. Test resources or empty test directories may still be present.

For code changes, inspect the existing module tests and backend fixtures first. From the project directory, the unit-test selection pattern is `mvn -pl dragon-rider-webapi -am test -Dmaven.test.skip=false -DskipITs=true`; use `verify` with `-DskipITs=false` only when the integration setup is ready. These commands are unverified in this environment; see the parent guide for source-header side effects and snapshot build limitations.

## Immediate subdirectories

| Child guide | Responsibility | Original files below |
| --- | --- | ---: |
| [src/](src/AGENTS.md) | Maven source layout for dragon-rider-webapi, separating production code/resources, test fixtures, and any local documentation/license assets. | 33 |

## Direct files

| File | Responsibility and useful details |
| --- | --- |
| [pom.xml](pom.xml) | Module Maven descriptor: coordinates, dependencies/scopes, and any build overrides. |
