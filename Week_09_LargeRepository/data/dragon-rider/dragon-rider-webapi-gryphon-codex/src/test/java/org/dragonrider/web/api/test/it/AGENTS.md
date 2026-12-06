<!-- Hierarchical repository guide. Keep paths and responsibilities aligned with the source. -->
# Agent guide: dragon-rider/dragon-rider-webapi-gryphon-codex/src/test/java/org/dragonrider/web/api/test/it

Test package for HTTP or backend integration scenarios and their application fixtures in dragon-rider-webapi-gryphon-codex.

Parent context: [../AGENTS.md](../AGENTS.md). Owning module: [dragon-rider-webapi-gryphon-codex](../../../../../../../../../AGENTS.md). Project overview: [architecture/build guide](../../../../../../../../../../AGENTS.md).

This is a leaf directory; there are no child directories in the inspected snapshot.

## Direct files

| File | Responsibility and useful details |
| --- | --- |
| [AbstractWebResourceTestIT.java](AbstractWebResourceTestIT.java) | Shared/inherited test support or fixture initialization; inspect the superclass for inherited tests. Declaration: `public abstract class AbstractWebResourceTestIT extends JerseyTest`. Methods: `initDRAGONRIDER`, `configure`, `toJson`, `resourcedragonridergonrider`, `resourceStore`, `resourceFeatures`, `resourceGroups`. 8 distinct public/protected method names in total. |
| [DRAGONRIDERResource2TestIT.java](DRAGONRIDERResource2TestIT.java) | JUnit test class with 7 local @Test methods; integration-test naming convention. Declaration: `public class DRAGONRIDERResource2TestIT extends AbstractWebResourceTestIT`. Methods: `testGet`, `testPostIsNotFlipped`, `testPostIsNotFlippedGET`, `testPostIsFlipped`, `testPostIsFlippedNotFound`, `testPostIsFlippedInvalidParameter`, `testPostIsFlippedWithParameters`. |
| [FeatureResource2DeleteTestIT.java](FeatureResource2DeleteTestIT.java) | JUnit test class with 2 local @Test methods; integration-test naming convention. Declaration: `public class FeatureResource2DeleteTestIT extends AbstractWebResourceTestIT`. Methods: `testGet_delete`, `testGet_deleteNotFound`. |
| [FeatureResource2GetTestIT.java](FeatureResource2GetTestIT.java) | JUnit test class with 2 local @Test methods; integration-test naming convention. Declaration: `public class FeatureResource2GetTestIT extends AbstractWebResourceTestIT`. Methods: `testGet_read`, `testGet_readNotFound`. |
| [FeatureResource2PostTestIT.java](FeatureResource2PostTestIT.java) | JUnit test class with 14 local @Test methods; integration-test naming convention. Declaration: `public class FeatureResource2PostTestIT extends AbstractWebResourceTestIT`. Methods: `testPost_enable`, `testPost_enableNotFound`, `testPost_disable`, `testPost_disableNotFound`, `testPost_grantRole`, `testPost_grantRoleFeatureDoesNotExist`, `testPost_removeRole`, `testPost_removeRoleFeatureDoesNotExist`, `testPost_removeRoleInvalidParameter`, `testPost_addToGroup`. 14 distinct public/protected method names in total. |
| [FeatureResource2PutCreateTestIT.java](FeatureResource2PutCreateTestIT.java) | JUnit test class with 1 local @Test method; integration-test naming convention. Declaration: `public class FeatureResource2PutCreateTestIT extends AbstractWebResourceTestIT`. Methods: `testPut_upsertIfNotExistCreateIt`. |
| [FeaturesResource2TestIT.java](FeaturesResource2TestIT.java) | JUnit test class with 1 local @Test method; integration-test naming convention. Declaration: `public class FeaturesResource2TestIT extends AbstractWebResourceTestIT`. Methods: `testGet`. |
| [GroupResourceTestIT.java](GroupResourceTestIT.java) | JUnit test class with 6 local @Test methods; integration-test naming convention. Declaration: `public class GroupResourceTestIT extends AbstractWebResourceTestIT`. Methods: `testGetReadGroup`, `testPostEnableGroup`, `testPostEnableGroupNotFound`, `testPostDisableGroup`, `testPostDisableGroupNotFound`. 6 distinct public/protected method names in total. Source includes TODO/FIXME notes. |
| [GroupsResourceGetTestIT.java](GroupsResourceGetTestIT.java) | JUnit test class with 1 local @Test method; integration-test naming convention. Declaration: `public class GroupsResourceGetTestIT extends AbstractWebResourceTestIT`. Methods: `getGroups`. Empty or null-only bodies include `readEntity`; inspect whether they are intentional no-ops or unfinished operations. |
| [RelicVaultResource2TestIT.java](RelicVaultResource2TestIT.java) | JUnit test class with 1 local @Test method; integration-test naming convention. Declaration: `public class RelicVaultResource2TestIT extends AbstractWebResourceTestIT`. Methods: `testGet`. |
| [SecuredDRAGONRIDERResourceTestIT.java](SecuredDRAGONRIDERResourceTestIT.java) | JUnit test class with 7 local @Test methods; integration-test naming convention. Declaration: `public class SecuredDRAGONRIDERResourceTestIT extends AbstractWebResourceTestIT`. Methods: `configure`, `toJson`, `resourcedragonridergonrider`, `resourceStore`, `resourceFeatures`, `resourceGroups`, `testKONotAuthorizedNoApiKeyNorCredentials`, `testOKWithApiKey`, `testKOWithInvalidApiKey`, `testOKWithCredentials`. 15 distinct public/protected method names in total. |
| [SecuredJersey2Application.java](SecuredJersey2Application.java) | Test fixture, example, or helper used by this module tests. Declaration: `public class SecuredJersey2Application extends DragonRiderApiApplicationGryphonCodex`. Methods: `getWebApiConfiguration`. |

## Change guidance

- Reuse the module test setup and shared contract superclasses; inspect inherited tests as well as local @Test methods.
- Keep referenced XML, SQL, properties, or backend fixtures aligned with test initialization. Integration naming and lifecycle are described in the module/project guides.

## Related project types imported here

| Type | Local consumers |
| --- | --- |
| [DragonRider](../../../../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/DragonRider.java) | `AbstractWebResourceTestIT`, `SecuredDRAGONRIDERResourceTestIT`, `SecuredJersey2Application` |
| [Feature](../../../../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/core/Feature.java) | `DRAGONRIDERResource2TestIT`, `FeatureResource2PutCreateTestIT`, `GroupResourceTestIT` |
| [InMemoryRelicVault](../../../../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/store/InMemoryRelicVault.java) | `DRAGONRIDERResource2TestIT`, `RelicVaultResource2TestIT`, `SecuredDRAGONRIDERResourceTestIT` |
| [ClientFilterStrategy](../../../../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/strategy/ClientFilterStrategy.java) | `DRAGONRIDERResource2TestIT` |
| [Util](../../../../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/utils/Util.java) | `SecuredJersey2Application` |
| [ApiConfig](../../../../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/web/ApiConfig.java) | `SecuredJersey2Application` |
| [ApiConfigBuilder](../../../../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/web/ApiConfigBuilder.java) | `SecuredJersey2Application` |
| [AssertDragonRider](../../../../../../../../../../dragon-rider-test/src/main/java/org/dragonrider/test/AssertDragonRider.java) | `AbstractWebResourceTestIT`, `SecuredDRAGONRIDERResourceTestIT` |
| [DragonRiderApiApplicationGryphonCodex](../../../../../../../../main/java/org/dragonrider/web/api/DragonRiderApiApplicationGryphonCodex.java) | `SecuredJersey2Application` |
| [ClientHttpUtils](../../../../../../../../main/java/org/dragonrider/web/api/utils/ClientHttpUtils.java) | `AbstractWebResourceTestIT`, `SecuredDRAGONRIDERResourceTestIT` |
| [RelicVaultHttp](../../../../../../../../main/java/org/dragonrider/web/jersey2/store/RelicVaultHttp.java) | `AbstractWebResourceTestIT`, `SecuredDRAGONRIDERResourceTestIT` |
| [SampleDragonRiderJersey2Application](../SampleDragonRiderJersey2Application.java) | `AbstractWebResourceTestIT` |
| [RelicVaultHttpTestIT](../../../store/RelicVaultHttpTestIT.java) | `AbstractWebResourceTestIT` |
| [DragonRiderJacksonMapper](../../../../../../../../../../dragon-rider-webapi/src/main/java/org/dragonrider/web/api/DragonRiderJacksonMapper.java) | `AbstractWebResourceTestIT`, `SecuredDRAGONRIDERResourceTestIT` |
| [DragonRiderResource](../../../../../../../../../../dragon-rider-webapi/src/main/java/org/dragonrider/web/api/resources/DragonRiderResource.java) | `AbstractWebResourceTestIT`, `SecuredDRAGONRIDERResourceTestIT` |
| [FeatureResource](../../../../../../../../../../dragon-rider-webapi/src/main/java/org/dragonrider/web/api/resources/FeatureResource.java) | `FeatureResource2DeleteTestIT`, `FeatureResource2GetTestIT`, `FeatureResource2PostTestIT` |
| [FeatureApiBean](../../../../../../../../../../dragon-rider-webapi/src/main/java/org/dragonrider/web/api/resources/domain/FeatureApiBean.java) | `FeatureResource2GetTestIT`, `FeatureResource2PutCreateTestIT` |
| [GroupDescApiBean](../../../../../../../../../../dragon-rider-webapi/src/main/java/org/dragonrider/web/api/resources/domain/GroupDescApiBean.java) | `GroupsResourceGetTestIT` |
