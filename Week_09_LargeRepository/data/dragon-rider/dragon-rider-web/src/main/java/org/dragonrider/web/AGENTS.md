<!-- Hierarchical repository guide. Keep paths and responsibilities aligned with the source. -->
# Agent guide: dragon-rider/dragon-rider-web/src/main/java/org/dragonrider/web

Servlet initialization and request dispatch for the controller-based administration console.

Parent context: [../AGENTS.md](../AGENTS.md). Owning module: [dragon-rider-web](../../../../../../AGENTS.md). Project overview: [architecture/build guide](../../../../../../../AGENTS.md).

## Immediate subdirectories

| Child guide | Responsibility | Original files below |
| --- | --- | ---: |
| [bean/](bean/AGENTS.md) | Console view models for runtime/store statistics and time intervals, plus web constants. | 3 |
| [console/](console/AGENTS.md) | Console message resolution and image-to-base64 caching for template rendering. | 2 |
| [controller/](controller/AGENTS.md) | GET/POST handlers for home, features, properties, settings, audit, usage charts, AJAX operations, and static resources. | 13 |
| [embedded/](embedded/AGENTS.md) | Older embedded console: HeraldServlet request handling, ConsoleOperations mutations, and ConsoleRenderer HTML rendering. | 5 |
| [taglib/](taglib/AGENTS.md) | JSP enable/disable feature tags and common feature lookup, scope, and lifecycle handling. | 4 |
| [thymeleaf/](thymeleaf/AGENTS.md) | Thymeleaf dialect, enable/disable attribute processors, and localization resolver. | 4 |
| [utils/](utils/AGENTS.md) | Web session/cookie utilities and file/image loading helpers. | 2 |

## Direct files

| File | Responsibility and useful details |
| --- | --- |
| [DragonRiderDispatcherServlet.java](DragonRiderDispatcherServlet.java) | Dispatches console GET/POST requests through the initialized controller infrastructure. Methods: `doGet`, `doPost`. |
| [DragonRiderServlet.java](DragonRiderServlet.java) | Initializes the facade provider, template engine, servlet-context attributes, and console controllers. Methods: `init`. 3 distinct public/protected method names in total. |
| [package-info.java](package-info.java) | Package declaration/documentation; no executable class is declared. |

## Change guidance

- Follow the existing module extension contracts and reuse its helpers/configuration. Related project types imported here are linked below.

## Related project types imported here

| Type | Local consumers |
| --- | --- |
| [DragonRider](../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/DragonRider.java) | `DragonRiderServlet` |
| [WebConstants](bean/WebConstants.java) | `DragonRiderDispatcherServlet` |
| [AbstractController](controller/AbstractController.java) | `DragonRiderServlet` |
| [AuditController](controller/AuditController.java) | `DragonRiderServlet` |
| [FeatureUsageController](controller/FeatureUsageController.java) | `DragonRiderServlet` |
| [FeaturesController](controller/FeaturesController.java) | `DragonRiderServlet` |
| [HomeController](controller/HomeController.java) | `DragonRiderServlet` |
| [InfosController](controller/InfosController.java) | `DragonRiderServlet` |
| [NotFoundController](controller/NotFoundController.java) | `DragonRiderServlet` |
| [OperationsController](controller/OperationsController.java) | `DragonRiderServlet` |
| [PropertiesController](controller/PropertiesController.java) | `DragonRiderServlet` |
| [SettingsController](controller/SettingsController.java) | `DragonRiderServlet` |
| [StaticResourceController](controller/StaticResourceController.java) | `DragonRiderServlet` |
| [TimeSeriesController](controller/TimeSeriesController.java) | `DragonRiderServlet` |
| [CustomMessageResolver](thymeleaf/CustomMessageResolver.java) | `DragonRiderServlet` |
