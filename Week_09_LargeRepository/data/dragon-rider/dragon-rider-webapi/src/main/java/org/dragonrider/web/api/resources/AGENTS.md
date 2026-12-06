<!-- Hierarchical repository guide. Keep paths and responsibilities aligned with the source. -->
# Agent guide: dragon-rider/dragon-rider-webapi/src/main/java/org/dragonrider/web/api/resources

Runtime classpath resources for dragon-rider-webapi.

Parent context: [../AGENTS.md](../AGENTS.md). Owning module: [dragon-rider-webapi](../../../../../../../../AGENTS.md). Project overview: [architecture/build guide](../../../../../../../../../AGENTS.md).

## Immediate subdirectories

| Child guide | Responsibility | Original files below |
| --- | --- | ---: |
| [domain/](domain/AGENTS.md) | Runtime classpath resources for dragon-rider-webapi. | 17 |

## Direct files

| File | Responsibility and useful details |
| --- | --- |
| [AbstractResource.java](AbstractResource.java) | JAX-RS resource for abstract operations. Methods: `getRepo`, `getRelicVault`, `getPropertyStore`, `setPropertyStore`. |
| [DragonRiderResource.java](DragonRiderResource.java) | JAX-RS resource for dragon rider operations. Methods: `check`, `checkPOST`. 4 distinct public/protected method names in total. Literal route annotations: `/dragonrider`. |
| [FeatureResource.java](FeatureResource.java) | JAX-RS resource for feature operations. Methods: `read`, `upsertFeature`, `deleteFeature`, `operationEnable`, `operationDisable`, `operationGrantRole`, `operationRemoveRole`, `operationAddGroup`, `operationRemoveGroup`. Literal route annotations: `/dragonrider/store/features/{uid}`. |
| [GroupResource.java](GroupResource.java) | JAX-RS resource for group operations. Methods: `read`, `operationEnable`, `operationDisableGroup`. Literal route annotations: `/dragonrider/store/groups/{groupName}`. |
| [MonitoringResource.java](MonitoringResource.java) | JAX-RS resource for monitoring operations. Methods: `getMonitoringStatus`, `getFeatureMonitoring`. Literal route annotations: `/dragonrider/monitoring`, `/{uid}`. |
| [package-info.java](package-info.java) | Package declaration/documentation; no executable class is declared. |
| [PropertyResource.java](PropertyResource.java) | JAX-RS resource for property operations. Methods: `read`, `upsertProperty`, `deleteProperty`, `operationUpdate`. Literal route annotations: `/dragonrider/propertyStore/properties/{name}`. |
| [PropertyStoreResource.java](PropertyStoreResource.java) | Property persistence adapter. Declaration: `public class PropertyStoreResource extends AbstractResource`. Methods: `readProperties`, `clearProperties`, `createSchema`, `clear`. 6 distinct public/protected method names in total. Literal route annotations: `/dragonrider/propertyStore`. |
| [RelicVaultResource.java](RelicVaultResource.java) | Feature persistence adapter/support. Declaration: `public class RelicVaultResource extends AbstractResource`. Methods: `readFeatures`, `readGroups`, `clearFeatures`, `createSchema`, `clear`. 7 distinct public/protected method names in total. Literal route annotations: `/dragonrider/store`. |
| [RuntimeExceptionMapper.java](RuntimeExceptionMapper.java) | Storage/domain conversion. Declaration: `public class RuntimeExceptionMapper implements ExceptionMapper<RuntimeException>`. Methods: `toResponse`. 2 distinct public/protected method names in total. |

## Change guidance

- Keep runtime resource names, schema URLs, and Java consumer expectations aligned; resources are packaged on the module classpath.

## Related project types imported here

| Type | Local consumers |
| --- | --- |
| [DragonRider](../../../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/DragonRider.java) | `AbstractResource` |
| [EventRepository](../../../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/audit/repository/EventRepository.java) | `AbstractResource` |
| [DragonRiderCacheProxy](../../../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/cache/DragonRiderCacheProxy.java) | `PropertyStoreResource`, `RelicVaultResource` |
| [Feature](../../../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/core/Feature.java) | `FeatureResource`, `GroupResource`, `RelicVaultResource` |
| [RelicVault](../../../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/core/RelicVault.java) | `AbstractResource` |
| [ToggleContext](../../../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/core/ToggleContext.java) | `DragonRiderResource` |
| [FeatureAccessException](../../../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/exception/FeatureAccessException.java) | `RuntimeExceptionMapper` |
| [FeatureAlreadyExistException](../../../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/exception/FeatureAlreadyExistException.java) | `RuntimeExceptionMapper` |
| [FeatureNotFoundException](../../../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/exception/FeatureNotFoundException.java) | `DragonRiderResource`, `FeatureResource`, `MonitoringResource`, `PropertyResource`, `RuntimeExceptionMapper` |
| [GroupNotFoundException](../../../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/exception/GroupNotFoundException.java) | `RuntimeExceptionMapper` |
| [PropertyAccessException](../../../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/exception/PropertyAccessException.java) | `RuntimeExceptionMapper` |
| [PropertyAlreadyExistException](../../../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/exception/PropertyAlreadyExistException.java) | `RuntimeExceptionMapper` |
| [PropertyNotFoundException](../../../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/exception/PropertyNotFoundException.java) | `PropertyResource`, `RuntimeExceptionMapper` |
| [Property](../../../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/property/Property.java) | `PropertyResource`, `PropertyStoreResource` |
| [PropertyStore](../../../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/property/store/PropertyStore.java) | `AbstractResource` |
| [AuthorizationsManager](../../../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/security/AuthorizationsManager.java) | `DragonRiderResource` |
| [MappingUtil](../../../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/utils/MappingUtil.java) | `FeatureResource` |
| [DragonRiderWebConstants](../../../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/web/DragonRiderWebConstants.java) | `DragonRiderResource`, `FeatureResource`, `GroupResource`, `PropertyResource`, `PropertyStoreResource`, `RelicVaultResource` |

Additional local dependencies are visible in the Java import lists.

## Related test entry points

- [dragon-rider/dragon-rider-webapi-gryphon-codex/src/test/java/org/dragonrider/web/api/test/it/FeatureResource2DeleteTestIT.java](../../../../../../../../../dragon-rider-webapi-gryphon-codex/src/test/java/org/dragonrider/web/api/test/it/FeatureResource2DeleteTestIT.java).
- [dragon-rider/dragon-rider-webapi-gryphon-codex/src/test/java/org/dragonrider/web/api/test/it/FeatureResource2GetTestIT.java](../../../../../../../../../dragon-rider-webapi-gryphon-codex/src/test/java/org/dragonrider/web/api/test/it/FeatureResource2GetTestIT.java).
- [dragon-rider/dragon-rider-webapi-gryphon-codex/src/test/java/org/dragonrider/web/api/test/it/FeatureResource2PostTestIT.java](../../../../../../../../../dragon-rider-webapi-gryphon-codex/src/test/java/org/dragonrider/web/api/test/it/FeatureResource2PostTestIT.java).
- [dragon-rider/dragon-rider-webapi-gryphon-codex/src/test/java/org/dragonrider/web/api/test/it/FeatureResource2PutCreateTestIT.java](../../../../../../../../../dragon-rider-webapi-gryphon-codex/src/test/java/org/dragonrider/web/api/test/it/FeatureResource2PutCreateTestIT.java).
- [dragon-rider/dragon-rider-webapi-gryphon-codex/src/test/java/org/dragonrider/web/api/test/it/GroupResourceTestIT.java](../../../../../../../../../dragon-rider-webapi-gryphon-codex/src/test/java/org/dragonrider/web/api/test/it/GroupResourceTestIT.java).
- [dragon-rider/dragon-rider-webapi-gryphon-codex/src/test/java/org/dragonrider/web/api/test/it/RelicVaultResource2TestIT.java](../../../../../../../../../dragon-rider-webapi-gryphon-codex/src/test/java/org/dragonrider/web/api/test/it/RelicVaultResource2TestIT.java).
