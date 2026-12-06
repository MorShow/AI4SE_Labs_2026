<!-- Hierarchical repository guide. Keep paths and responsibilities aligned with the source. -->
# Agent guide: dragon-rider/dragon-rider-web

Servlet administration consoles, controller and Thymeleaf views, JSP feature tags, localization, and bundled browser assets.

Parent context: [../AGENTS.md](../AGENTS.md). Project overview: [architecture/build guide](../AGENTS.md).

## Module relationships

- Parent build: [project architecture and build guide](../AGENTS.md).
- Maven artifact: `org.dragon-rider:dragon-rider-web`; declared/inherited version `1.8.3`.
- Reactor membership: listed in the parent POM.

Two console implementations coexist: embedded/HeraldServlet renders the older console; DragonRiderDispatcherServlet uses DragonRiderServlet initialization, controllers, views, and static assets. Trace the configured servlet before changing console behavior.

| Direct dependency | Scope | Local guide, when present |
| --- | --- | --- |
| `dragon-rider-core` | compile | [dragon-rider-core](../dragon-rider-core/AGENTS.md) |
| `commons-io` | compile | External artifact |
| `commons-fileupload` | compile | External artifact |
| `servlet-api` | provided | External artifact |
| `jsp-api` | provided | External artifact |
| `jstl` | compile | External artifact |
| `activation` | compile | External artifact |
| `jaxb-api` | compile | External artifact |
| `taglibs-standard-impl` | compile | External artifact |
| `thymeleaf` | compile | External artifact |
| `junit` | test | External artifact |
| `mockito-core` | test | External artifact |
| `spring-test` | test | External artifact |
| `javax.servlet-api` | test | External artifact |
| `jcl-over-slf4j` | compile | External artifact |

## Implementation and test entry points

- [src/main/java/org/dragonrider/web](src/main/java/org/dragonrider/web/AGENTS.md): Servlet initialization and request dispatch for the controller-based administration console.
- [src/main/java/org/dragonrider/web/bean](src/main/java/org/dragonrider/web/bean/AGENTS.md): Console view models for runtime/store statistics and time intervals, plus web constants.
- [src/main/java/org/dragonrider/web/console](src/main/java/org/dragonrider/web/console/AGENTS.md): Console message resolution and image-to-base64 caching for template rendering.
- [src/main/java/org/dragonrider/web/controller](src/main/java/org/dragonrider/web/controller/AGENTS.md): GET/POST handlers for home, features, properties, settings, audit, usage charts, AJAX operations, and static resources.
- [src/main/java/org/dragonrider/web/embedded](src/main/java/org/dragonrider/web/embedded/AGENTS.md): Older embedded console: HeraldServlet request handling, ConsoleOperations mutations, and ConsoleRenderer HTML rendering.
- [src/main/java/org/dragonrider/web/taglib](src/main/java/org/dragonrider/web/taglib/AGENTS.md): JSP enable/disable feature tags and common feature lookup, scope, and lifecycle handling.
- [src/main/java/org/dragonrider/web/thymeleaf](src/main/java/org/dragonrider/web/thymeleaf/AGENTS.md): Thymeleaf dialect, enable/disable attribute processors, and localization resolver.
- [src/main/java/org/dragonrider/web/utils](src/main/java/org/dragonrider/web/utils/AGENTS.md): Web session/cookie utilities and file/image loading helpers.

Test package guides: [src/test/java/org/dragonrider/web/taglib](src/test/java/org/dragonrider/web/taglib/AGENTS.md).

For code changes, inspect the existing module tests and backend fixtures first. From the project directory, the unit-test selection pattern is `mvn -pl dragon-rider-web -am test -Dmaven.test.skip=false -DskipITs=true`; use `verify` with `-DskipITs=false` only when the integration setup is ready. These commands are unverified in this environment; see the parent guide for source-header side effects and snapshot build limitations.

## Immediate subdirectories

| Child guide | Responsibility | Original files below |
| --- | --- | ---: |
| [src/](src/AGENTS.md) | Maven source layout for dragon-rider-web, separating production code/resources, test fixtures, and any local documentation/license assets. | 163 |

## Direct files

| File | Responsibility and useful details |
| --- | --- |
| [pom.xml](pom.xml) | Module Maven descriptor: coordinates, dependencies/scopes, and any build overrides. |
