<!-- Hierarchical repository guide. Keep paths and responsibilities aligned with the source. -->
# Agent guide: dragon-rider/dragon-rider-webapi-gryphon-codex/src/test/java/org/dragonrider/web/api/test

Test package and support fixtures for jersey 2 application wiring, request filters, HTTP client utilities, REST-backed stores, and HTTP integration tests.

Parent context: [../AGENTS.md](../AGENTS.md). Owning module: [dragon-rider-webapi-gryphon-codex](../../../../../../../../AGENTS.md). Project overview: [architecture/build guide](../../../../../../../../../AGENTS.md).

## Immediate subdirectories

| Child guide | Responsibility | Original files below |
| --- | --- | ---: |
| [embedded/](embedded/AGENTS.md) | Test package for embedded HTTP application setup and requests in dragon-rider-webapi-gryphon-codex. | 1 |
| [filter/](filter/AGENTS.md) | Test package for API-key and authorization request filtering in dragon-rider-webapi-gryphon-codex. | 3 |
| [it/](it/AGENTS.md) | Test package for HTTP or backend integration scenarios and their application fixtures in dragon-rider-webapi-gryphon-codex. | 12 |

## Direct files

| File | Responsibility and useful details |
| --- | --- |
| [ApiKeyBeanTest.java](ApiKeyBeanTest.java) | JUnit test class with 1 local @Test method. Declaration: `public class ApiKeyBeanTest`. Methods: `ApiKeyinit`. |
| [Base64EncodingTest.java](Base64EncodingTest.java) | JUnit test class with 1 local @Test method. Declaration: `public class Base64EncodingTest`. Methods: `testProduceHTTBasicHeader`. |
| [JacksonMarshallingTest.java](JacksonMarshallingTest.java) | JUnit test class with 1 local @Test method. Declaration: `public class JacksonMarshallingTest`. Methods: `init`, `testMarshall`. |
| [SampleDragonRiderJersey2Application.java](SampleDragonRiderJersey2Application.java) | Test fixture, example, or helper used by this module tests. Declaration: `public class SampleDragonRiderJersey2Application extends DragonRiderApiApplicationGryphonCodex`. Methods: `getWebApiConfiguration`. |

## Change guidance

- Reuse the module test setup and shared contract superclasses; inspect inherited tests as well as local @Test methods.
- Keep referenced XML, SQL, properties, or backend fixtures aligned with test initialization. Integration naming and lifecycle are described in the module/project guides.

## Related project types imported here

| Type | Local consumers |
| --- | --- |
| [DragonRider](../../../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/DragonRider.java) | `SampleDragonRiderJersey2Application` |
| [ApiConfig](../../../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/web/ApiConfig.java) | `SampleDragonRiderJersey2Application` |
| [DragonRiderApiApplicationGryphonCodex](../../../../../../../main/java/org/dragonrider/web/api/DragonRiderApiApplicationGryphonCodex.java) | `SampleDragonRiderJersey2Application` |
| [ApiKey](../../../../../../../main/java/org/dragonrider/web/api/filter/ApiKey.java) | `ApiKeyBeanTest` |
| [DragonRiderJacksonMapper](../../../../../../../../../dragon-rider-webapi/src/main/java/org/dragonrider/web/api/DragonRiderJacksonMapper.java) | `JacksonMarshallingTest` |
| [DragonRiderStatusApiBean](../../../../../../../../../dragon-rider-webapi/src/main/java/org/dragonrider/web/api/resources/domain/DragonRiderStatusApiBean.java) | `JacksonMarshallingTest` |
