<!-- Hierarchical repository guide. Keep paths and responsibilities aligned with the source. -->
# Agent guide: dragon-rider/dragon-rider-webapi-gryphon-codex/src/main/java/org/dragonrider/web/jersey2/store

HTTP implementations of feature and property stores that call the REST API.

Parent context: [../AGENTS.md](../AGENTS.md). Owning module: [dragon-rider-webapi-gryphon-codex](../../../../../../../../AGENTS.md). Project overview: [architecture/build guide](../../../../../../../../../AGENTS.md).

This is a leaf directory; there are no child directories in the inspected snapshot.

## Direct files

| File | Responsibility and useful details |
| --- | --- |
| [PropertyStoreHttp.java](PropertyStoreHttp.java) | Property persistence adapter. Declaration: `public class PropertyStoreHttp extends AbstractPropertyStore`. Methods: `existProperty`, `createProperty`, `readProperty`, `deleteProperty`, `readAllProperties`, `listPropertyNames`, `clear`, `createSchema`, `buildAuthorization4ApiKey`, `buildAuthorization4UserName`. 11 distinct public/protected method names in total. |
| [RelicVaultHttp.java](RelicVaultHttp.java) | Feature persistence adapter/support. Declaration: `public class RelicVaultHttp extends AbstractRelicVault`. Methods: `read`, `enable`, `disable`, `exist`, `create`, `readAll`, `delete`, `update`, `grantRoleOnFeature`, `removeRoleFromFeature`. 22 distinct public/protected method names in total. |

## Change guidance

- Preserve the core persistence contract and representation shape for feature permissions, groups, strategies, and custom properties.
- Use existing adapter contract suites from dragon-rider-test. Inspect stub/null-return paths before relying on an operation.

## Related project types imported here

| Type | Local consumers |
| --- | --- |
| [Feature](../../../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/core/Feature.java) | `RelicVaultHttp` |
| [FeatureAccessException](../../../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/exception/FeatureAccessException.java) | `PropertyStoreHttp`, `RelicVaultHttp` |
| [FeatureAlreadyExistException](../../../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/exception/FeatureAlreadyExistException.java) | `RelicVaultHttp` |
| [FeatureNotFoundException](../../../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/exception/FeatureNotFoundException.java) | `RelicVaultHttp` |
| [GroupNotFoundException](../../../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/exception/GroupNotFoundException.java) | `RelicVaultHttp` |
| [PropertyAccessException](../../../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/exception/PropertyAccessException.java) | `PropertyStoreHttp` |
| [PropertyAlreadyExistException](../../../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/exception/PropertyAlreadyExistException.java) | `PropertyStoreHttp` |
| [PropertyNotFoundException](../../../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/exception/PropertyNotFoundException.java) | `PropertyStoreHttp` |
| [Property](../../../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/property/Property.java) | `PropertyStoreHttp` |
| [AbstractPropertyStore](../../../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/property/store/AbstractPropertyStore.java) | `PropertyStoreHttp` |
| [AbstractRelicVault](../../../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/store/AbstractRelicVault.java) | `RelicVaultHttp` |
| [Util](../../../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/utils/Util.java) | `PropertyStoreHttp`, `RelicVaultHttp` |
| [PropertyJsonParser](../../../../../../../../../dragon-rider-utils-json/src/main/java/org/dragonrider/utils/json/PropertyJsonParser.java) | `PropertyStoreHttp` |
| [ClientHttpUtils](../../api/utils/ClientHttpUtils.java) | `PropertyStoreHttp`, `RelicVaultHttp` |
| [FeatureApiBean](../../../../../../../../../dragon-rider-webapi/src/main/java/org/dragonrider/web/api/resources/domain/FeatureApiBean.java) | `RelicVaultHttp` |
| [PropertyApiBean](../../../../../../../../../dragon-rider-webapi/src/main/java/org/dragonrider/web/api/resources/domain/PropertyApiBean.java) | `PropertyStoreHttp` |

## Related test entry points

- [dragon-rider/dragon-rider-webapi-gryphon-codex/src/test/java/org/dragonrider/web/store/RelicVaultHttpTest.java](../../../../../../../test/java/org/dragonrider/web/store/RelicVaultHttpTest.java).
- [dragon-rider/dragon-rider-webapi-gryphon-codex/src/test/java/org/dragonrider/web/store/RelicVaultHttpTestIT.java](../../../../../../../test/java/org/dragonrider/web/store/RelicVaultHttpTestIT.java).
