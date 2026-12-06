<!-- Hierarchical repository guide. Keep paths and responsibilities aligned with the source. -->
# Agent guide: dragon-rider/dragon-rider-webapi/src/main/java/org/dragonrider/web/api

Shared Jackson provider and Swagger configuration for REST API implementations.

Parent context: [../AGENTS.md](../AGENTS.md). Owning module: [dragon-rider-webapi](../../../../../../../AGENTS.md). Project overview: [architecture/build guide](../../../../../../../../AGENTS.md).

## Immediate subdirectories

| Child guide | Responsibility | Original files below |
| --- | --- | ---: |
| [resources/](resources/AGENTS.md) | Runtime classpath resources for dragon-rider-webapi. | 27 |
| [security/](security/AGENTS.md) | JAX-RS security context implementation and its thread-local holder. | 3 |

## Direct files

| File | Responsibility and useful details |
| --- | --- |
| [DragonRiderJacksonMapper.java](DragonRiderJacksonMapper.java) | Storage/domain conversion. Declaration: `public class DragonRiderJacksonMapper extends DragonRiderCustomObjectMapper implements ContextResolver<ObjectMapper>`. Methods: `getContext`. |
| [DragonRiderSwaggerConfiguration.java](DragonRiderSwaggerConfiguration.java) | Shared Swagger BeanConfig construction for the REST resources. Methods: `getBeanConfig`. Source includes TODO/FIXME notes. |
| [package-info.java](package-info.java) | Package declaration/documentation; no executable class is declared. |

## Change guidance

- Keep endpoint paths, request/response representations, status codes, security context, and consuming HTTP stores aligned with the Jersey integration tests.

## Related project types imported here

| Type | Local consumers |
| --- | --- |
| [DragonRiderCustomObjectMapper](../../../../../../../../dragon-rider-utils-json/src/main/java/org/dragonrider/utils/json/DragonRiderCustomObjectMapper.java) | `DragonRiderJacksonMapper` |
