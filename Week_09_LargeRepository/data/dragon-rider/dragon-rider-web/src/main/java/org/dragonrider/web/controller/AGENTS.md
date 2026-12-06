<!-- Hierarchical repository guide. Keep paths and responsibilities aligned with the source. -->
# Agent guide: dragon-rider/dragon-rider-web/src/main/java/org/dragonrider/web/controller

GET/POST handlers for home, features, properties, settings, audit, usage charts, AJAX operations, and static resources.

Parent context: [../AGENTS.md](../AGENTS.md). Owning module: [dragon-rider-web](../../../../../../../AGENTS.md). Project overview: [architecture/build guide](../../../../../../../../AGENTS.md).

This is a leaf directory; there are no child directories in the inspected snapshot.

## Direct files

| File | Responsibility and useful details |
| --- | --- |
| [AbstractController.java](AbstractController.java) | Console request controller for abstract behavior. Methods: `post`, `parseQuery`, `buildQuery`. 11 distinct public/protected method names in total. Empty or null-only bodies include `catch`; inspect whether they are intentional no-ops or unfinished operations. |
| [AdminConsoleController.java](AdminConsoleController.java) | Console request controller for admin console behavior. |
| [AuditController.java](AuditController.java) | Console request controller for audit behavior. Methods: `post`. 2 distinct public/protected method names in total. |
| [FeaturesController.java](FeaturesController.java) | Console request controller for features behavior. Methods: `post`. 2 distinct public/protected method names in total. Empty or null-only bodies include `if`; inspect whether they are intentional no-ops or unfinished operations. |
| [FeatureUsageController.java](FeatureUsageController.java) | Console request controller for feature usage behavior. Methods: `post`. 2 distinct public/protected method names in total. |
| [HomeController.java](HomeController.java) | Console request controller for home behavior. Methods: `post`. 2 distinct public/protected method names in total. |
| [InfosController.java](InfosController.java) | Console request controller for infos behavior. Methods: `post`. 2 distinct public/protected method names in total. |
| [NotFoundController.java](NotFoundController.java) | Console request controller for not found behavior. Methods: `post`. 2 distinct public/protected method names in total. Empty or null-only bodies include `post`; inspect whether they are intentional no-ops or unfinished operations. |
| [OperationsController.java](OperationsController.java) | Console request controller for operations behavior. Methods: `post`. 2 distinct public/protected method names in total. Empty or null-only bodies include `post`; inspect whether they are intentional no-ops or unfinished operations. |
| [PropertiesController.java](PropertiesController.java) | Console request controller for properties behavior. Methods: `post`. 2 distinct public/protected method names in total. |
| [SettingsController.java](SettingsController.java) | Console request controller for settings behavior. Methods: `post`. 2 distinct public/protected method names in total. |
| [StaticResourceController.java](StaticResourceController.java) | Console request controller for static resource behavior. Methods: `post`. 2 distinct public/protected method names in total. |
| [TimeSeriesController.java](TimeSeriesController.java) | Console request controller for time series behavior. Methods: `post`. 2 distinct public/protected method names in total. |

## Change guidance

- Follow the existing module extension contracts and reuse its helpers/configuration. Related project types imported here are linked below.

## Related project types imported here

| Type | Local consumers |
| --- | --- |
| [DragonRider](../../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/DragonRider.java) | `AbstractController`, `AuditController`, `FeatureUsageController`, `FeaturesController`, `HomeController`, `InfosController`, `NotFoundController`, `OperationsController`, `PropertiesController`, `SettingsController`, `StaticResourceController`, `TimeSeriesController` |
| [Event](../../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/audit/Event.java) | `OperationsController` |
| [EventQueryDefinition](../../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/audit/EventQueryDefinition.java) | `AbstractController`, `AuditController`, `FeatureUsageController`, `OperationsController`, `TimeSeriesController` |
| [BarChart](../../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/audit/chart/BarChart.java) | `OperationsController` |
| [PieChart](../../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/audit/chart/PieChart.java) | `OperationsController` |
| [TimeSeriesChart](../../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/audit/chart/TimeSeriesChart.java) | `OperationsController` |
| [DragonRiderCacheProxy](../../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/cache/DragonRiderCacheProxy.java) | `HomeController` |
| [Feature](../../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/core/Feature.java) | `FeaturesController`, `OperationsController` |
| [ToggleDoctrine](../../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/core/ToggleDoctrine.java) | `FeaturesController` |
| [Property](../../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/property/Property.java) | `OperationsController`, `PropertiesController` |
| [PropertyFactory](../../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/property/util/PropertyFactory.java) | `PropertiesController` |
| [MappingUtil](../../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/utils/MappingUtil.java) | `FeaturesController` |
| [Util](../../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/utils/Util.java) | `AbstractController`, `FeaturesController`, `PropertiesController`, `SettingsController` |
| [HomeBean](../bean/HomeBean.java) | `HomeController` |
| [WebConstants](../bean/WebConstants.java) | `AbstractController`, `AuditController`, `FeatureUsageController`, `FeaturesController`, `HomeController`, `OperationsController`, `PropertiesController`, `SettingsController`, `TimeSeriesController` |
| [ConsoleOperations](../embedded/ConsoleOperations.java) | `FeaturesController`, `PropertiesController` |
| [FileUtils](../utils/FileUtils.java) | `StaticResourceController` |
