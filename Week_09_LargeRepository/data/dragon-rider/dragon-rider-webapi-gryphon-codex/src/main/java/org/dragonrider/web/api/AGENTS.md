<!-- Hierarchical repository guide. Keep paths and responsibilities aligned with the source. -->
# Agent guide: dragon-rider/dragon-rider-webapi-gryphon-codex/src/main/java/org/dragonrider/web/api

Jersey ResourceConfig application, dependency binding, resource scanning, Swagger, and filter registration.

Parent context: [../AGENTS.md](../AGENTS.md). Owning module: [dragon-rider-webapi-gryphon-codex](../../../../../../../AGENTS.md). Project overview: [architecture/build guide](../../../../../../../../AGENTS.md).

## Immediate subdirectories

| Child guide | Responsibility | Original files below |
| --- | --- | ---: |
| [filter/](filter/AGENTS.md) | API-key identification filter and Jersey application/request event listeners. | 4 |
| [security/](security/AGENTS.md) | Jersey request authentication/authorization filters that use shared ApiConfig and security contexts. | 2 |
| [utils/](utils/AGENTS.md) | Jersey client construction, HTTP invocation, and authorization header formatting. | 1 |

## Direct files

| File | Responsibility and useful details |
| --- | --- |
| [DragonRiderApiApplicationGryphonCodex.java](DragonRiderApiApplicationGryphonCodex.java) | Jersey ResourceConfig: binds DragonRider, discovers resources, and registers Swagger and request filters. Methods: `configure`, `init`. 3 distinct public/protected method names in total. |
| [package-info.java](package-info.java) | Package declaration/documentation; no executable class is declared. |

## Change guidance

- Keep endpoint paths, request/response representations, status codes, security context, and consuming HTTP stores aligned with the Jersey integration tests.

## Related project types imported here

| Type | Local consumers |
| --- | --- |
| [DragonRider](../../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/DragonRider.java) | `DragonRiderApiApplicationGryphonCodex` |
| [ApiConfig](../../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/web/ApiConfig.java) | `DragonRiderApiApplicationGryphonCodex` |
| [JerseyApplicationEventListener](filter/JerseyApplicationEventListener.java) | `DragonRiderApiApplicationGryphonCodex` |
| [JerseyRequestEventListener](filter/JerseyRequestEventListener.java) | `DragonRiderApiApplicationGryphonCodex` |
| [DragonRiderAuthenticationFilter](security/DragonRiderAuthenticationFilter.java) | `DragonRiderApiApplicationGryphonCodex` |
| [DragonRiderAuthorizationFilter](security/DragonRiderAuthorizationFilter.java) | `DragonRiderApiApplicationGryphonCodex` |
| [DragonRiderResource](../../../../../../../../dragon-rider-webapi/src/main/java/org/dragonrider/web/api/resources/DragonRiderResource.java) | `DragonRiderApiApplicationGryphonCodex` |
