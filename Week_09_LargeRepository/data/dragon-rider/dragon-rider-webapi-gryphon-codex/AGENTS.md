<!-- Hierarchical repository guide. Keep paths and responsibilities aligned with the source. -->
# Agent guide: dragon-rider/dragon-rider-webapi-gryphon-codex

Jersey 2 application wiring, request filters, HTTP client utilities, REST-backed stores, and HTTP integration tests.

Parent context: [../AGENTS.md](../AGENTS.md). Project overview: [architecture/build guide](../AGENTS.md).

## Module relationships

- Parent build: [project architecture and build guide](../AGENTS.md).
- Maven artifact: `org.dragon-rider:dragon-rider-webapi-gryphon-codex`; declared/inherited version `1.8.3`.
- Reactor membership: listed in the parent POM.

Depends on dragon-rider-webapi. The application registers Jersey/Swagger and authentication/authorization filters; HTTP stores consume the same API. The POM overrides Surefire skip/argLine settings, so inspect its effective test configuration.

| Direct dependency | Scope | Local guide, when present |
| --- | --- | --- |
| `dragon-rider-webapi` | compile | [dragon-rider-webapi](../dragon-rider-webapi/AGENTS.md) |
| `javax.ws.rs-api` | compile | External artifact |
| `dragon-rider-utils-json` | compile | [dragon-rider-utils-json](../dragon-rider-utils-json/AGENTS.md) |
| `jackson-core` | compile | External artifact |
| `jackson-annotations` | compile | External artifact |
| `jackson-databind` | compile | External artifact |
| `jackson-dataformat-xml` | compile | External artifact |
| `jackson-dataformat-yaml` | compile | External artifact |
| `jackson-datatype-joda` | compile | External artifact |
| `jackson-jaxrs-base` | compile | External artifact |
| `jackson-jaxrs-json-provider` | compile | External artifact |
| `jsr250-api` | compile | External artifact |
| `jersey-client` | compile | External artifact |
| `jersey-common` | compile | External artifact |
| `jersey-server` | compile | External artifact |
| `jersey-media-json-jackson` | compile | External artifact |
| `jersey-container-servlet` | compile | External artifact |
| `jersey-grizzly-connector` | compile | External artifact |
| `jersey-test-framework-core` | compile | External artifact |
| `jersey-test-framework-provider-grizzly2` | compile | External artifact |
| `grizzly-http-servlet` | compile | External artifact |
| `javax.servlet-api` | provided | External artifact |
| `swagger-jersey2-jaxrs` | compile | External artifact |
| `dragon-rider-test` | test | [dragon-rider-test](../dragon-rider-test/AGENTS.md) |
| `spring-test` | test | External artifact |
| `junit` | test | External artifact |
| `mockito-all` | test | External artifact |
| `jcl-over-slf4j` | test | External artifact |
| `logback-classic` | test | External artifact |

## Implementation and test entry points

- [src/main/java/org/dragonrider/web/api](src/main/java/org/dragonrider/web/api/AGENTS.md): Jersey ResourceConfig application, dependency binding, resource scanning, Swagger, and filter registration.
- [src/main/java/org/dragonrider/web/api/filter](src/main/java/org/dragonrider/web/api/filter/AGENTS.md): API-key identification filter and Jersey application/request event listeners.
- [src/main/java/org/dragonrider/web/api/security](src/main/java/org/dragonrider/web/api/security/AGENTS.md): Jersey request authentication/authorization filters that use shared ApiConfig and security contexts.
- [src/main/java/org/dragonrider/web/api/utils](src/main/java/org/dragonrider/web/api/utils/AGENTS.md): Jersey client construction, HTTP invocation, and authorization header formatting.
- [src/main/java/org/dragonrider/web/jersey2/store](src/main/java/org/dragonrider/web/jersey2/store/AGENTS.md): HTTP implementations of feature and property stores that call the REST API.

Test package guides: [src/test/java/org/dragonrider/web/api/test](src/test/java/org/dragonrider/web/api/test/AGENTS.md), [src/test/java/org/dragonrider/web/api/test/embedded](src/test/java/org/dragonrider/web/api/test/embedded/AGENTS.md), [src/test/java/org/dragonrider/web/api/test/filter](src/test/java/org/dragonrider/web/api/test/filter/AGENTS.md), [src/test/java/org/dragonrider/web/api/test/it](src/test/java/org/dragonrider/web/api/test/it/AGENTS.md), [src/test/java/org/dragonrider/web/store](src/test/java/org/dragonrider/web/store/AGENTS.md).

Module-level build plugins: `maven-surefire-plugin`. Parent plugins are inherited as described in the project guide.

For code changes, inspect the existing module tests and backend fixtures first. From the project directory, the unit-test selection pattern is `mvn -pl dragon-rider-webapi-gryphon-codex -am test -Dmaven.test.skip=false -DskipITs=true`; use `verify` with `-DskipITs=false` only when the integration setup is ready. These commands are unverified in this environment; see the parent guide for source-header side effects and snapshot build limitations.

## Immediate subdirectories

| Child guide | Responsibility | Original files below |
| --- | --- | ---: |
| [src/](src/AGENTS.md) | Maven source layout for dragon-rider-webapi-gryphon-codex, separating production code/resources, test fixtures, and any local documentation/license assets. | 36 |

## Direct files

| File | Responsibility and useful details |
| --- | --- |
| [pom.xml](pom.xml) | Module Maven descriptor: coordinates, dependencies/scopes, and any build overrides. |
