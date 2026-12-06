<!-- Hierarchical repository guide. Keep paths and responsibilities aligned with the source. -->
# Agent guide: dragon-rider/dragon-rider-webapi/src/main/java/org/dragonrider/web/api/resources/domain

Runtime classpath resources for dragon-rider-webapi.

Parent context: [../AGENTS.md](../AGENTS.md). Owning module: [dragon-rider-webapi](../../../../../../../../../AGENTS.md). Project overview: [architecture/build guide](../../../../../../../../../../AGENTS.md).

This is a leaf directory; there are no child directories in the inspected snapshot.

## Direct files

| File | Responsibility and useful details |
| --- | --- |
| [AuthorizationsManagerApiBean.java](AuthorizationsManagerApiBean.java) | REST representation of authorizations manager data. Methods: `getType`, `setType`, `getPermissions`, `setPermissions`. |
| [BarChartApiBean.java](BarChartApiBean.java) | REST representation of bar chart data. Methods: `getTitle`, `setTitle`, `getSeries`, `setSeries`. |
| [BarSeriesApiBean.java](BarSeriesApiBean.java) | REST representation of bar series data. Methods: `getLabel`, `setLabel`, `getColor`, `setColor`. |
| [CacheApiBean.java](CacheApiBean.java) | REST representation of cache data. Methods: `getCacheProvider`, `setCacheProvider`, `getCacheStore`, `setCacheStore`, `getFeatureNames`, `setFeatureNames`, `getPropertyNames`, `setPropertyNames`. |
| [DragonRiderStatusApiBean.java](DragonRiderStatusApiBean.java) | REST representation of dragon rider status data. Methods: `getUptime`, `setUptime`, `isAutocreate`, `setAutocreate`, `getVersion`, `setVersion`, `getFeaturesStore`, `setFeaturesStore`, `getEventRepository`, `setEventRepository`. 12 distinct public/protected method names in total. |
| [EventRepositoryApiBean.java](EventRepositoryApiBean.java) | Audit event persistence adapter/support. Declaration: `public class EventRepositoryApiBean`. Methods: `getType`, `setType`, `getHitCount`, `setHitCount`, `getEventsPie`, `setEventsPie`, `getBarChart`, `setBarChart`. |
| [FeatureApiBean.java](FeatureApiBean.java) | REST representation of feature data. Methods: `getUid`, `setUid`, `isEnable`, `setEnable`, `getDescription`, `setDescription`, `getGroup`, `setGroup`, `getPermissions`, `setPermissions`. 14 distinct public/protected method names in total. |
| [FeatureMonitoringApiBean.java](FeatureMonitoringApiBean.java) | REST representation of feature monitoring data. Methods: `getFeatureName`, `setFeatureName`, `getEventsPie`, `setEventsPie`, `getBarChart`, `setBarChart`, `getHitCount`, `setHitCount`. |
| [GroupApiBean.java](GroupApiBean.java) | REST representation of group data. Methods: `getGroupName`, `setGroupName`, `getFeatures`, `setFeatures`. |
| [GroupDescApiBean.java](GroupDescApiBean.java) | REST representation of group desc data. Methods: `getGroupName`, `setGroupName`, `getFeatures`, `setFeatures`. |
| [package-info.java](package-info.java) | Package declaration/documentation; no executable class is declared. |
| [PieChartApiBean.java](PieChartApiBean.java) | REST representation of pie chart data. Methods: `getTitle`, `setTitle`, `getSectors`, `setSectors`. |
| [PieSectorApiBean.java](PieSectorApiBean.java) | REST representation of pie sector data. Methods: `getLabel`, `setLabel`, `getValue`, `setValue`, `getColor`, `setColor`. |
| [PropertyApiBean.java](PropertyApiBean.java) | REST representation of property data. Methods: `asProperty`. 11 distinct public/protected method names in total. |
| [PropertyStoreApiBean.java](PropertyStoreApiBean.java) | Property persistence adapter. Declaration: `public class PropertyStoreApiBean`. Methods: `getType`, `setType`, `getCache`, `setCache`, `getNumberOfProperties`, `setNumberOfProperties`, `getProperties`, `setProperties`. |
| [RelicVaultApiBean.java](RelicVaultApiBean.java) | Feature persistence adapter/support. Declaration: `public class RelicVaultApiBean`. Methods: `getType`, `setType`, `getNumberOfFeatures`, `setNumberOfFeatures`, `getNumberOfGroups`, `setNumberOfGroups`, `getFeatures`, `setFeatures`, `getGroups`, `setGroups`. 12 distinct public/protected method names in total. |
| [ToggleDoctrineApiBean.java](ToggleDoctrineApiBean.java) | REST representation of toggle doctrine data. Methods: `getType`, `setType`, `getInitParams`, `setInitParams`. |

## Change guidance

- Keep runtime resource names, schema URLs, and Java consumer expectations aligned; resources are packaged on the module classpath.

## Related project types imported here

| Type | Local consumers |
| --- | --- |
| [DragonRider](../../../../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/DragonRider.java) | `DragonRiderStatusApiBean` |
| [EventQueryDefinition](../../../../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/audit/EventQueryDefinition.java) | `EventRepositoryApiBean` |
| [BarChart](../../../../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/audit/chart/BarChart.java) | `BarChartApiBean` |
| [PieChart](../../../../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/audit/chart/PieChart.java) | `PieChartApiBean` |
| [Serie](../../../../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/audit/chart/Serie.java) | `BarChartApiBean`, `BarSeriesApiBean`, `PieChartApiBean`, `PieSectorApiBean` |
| [EventRepository](../../../../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/audit/repository/EventRepository.java) | `EventRepositoryApiBean` |
| [DragonRiderCacheProxy](../../../../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/cache/DragonRiderCacheProxy.java) | `CacheApiBean`, `PropertyStoreApiBean`, `RelicVaultApiBean` |
| [Feature](../../../../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/core/Feature.java) | `FeatureApiBean` |
| [RelicVault](../../../../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/core/RelicVault.java) | `CacheApiBean`, `RelicVaultApiBean` |
| [ToggleDoctrine](../../../../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/core/ToggleDoctrine.java) | `ToggleDoctrineApiBean` |
| [Property](../../../../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/property/Property.java) | `FeatureApiBean`, `PropertyApiBean` |
| [PropertyStore](../../../../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/property/store/PropertyStore.java) | `CacheApiBean`, `PropertyStoreApiBean` |
| [PropertyFactory](../../../../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/property/util/PropertyFactory.java) | `PropertyApiBean` |
| [AuthorizationsManager](../../../../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/security/AuthorizationsManager.java) | `AuthorizationsManagerApiBean` |
