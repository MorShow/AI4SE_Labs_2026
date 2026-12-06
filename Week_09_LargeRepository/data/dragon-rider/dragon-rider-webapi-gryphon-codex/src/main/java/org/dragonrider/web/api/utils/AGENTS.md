<!-- Hierarchical repository guide. Keep paths and responsibilities aligned with the source. -->
# Agent guide: dragon-rider/dragon-rider-webapi-gryphon-codex/src/main/java/org/dragonrider/web/api/utils

Jersey client construction, HTTP invocation, and authorization header formatting.

Parent context: [../AGENTS.md](../AGENTS.md). Owning module: [dragon-rider-webapi-gryphon-codex](../../../../../../../../AGENTS.md). Project overview: [architecture/build guide](../../../../../../../../../AGENTS.md).

This is a leaf directory; there are no child directories in the inspected snapshot.

## Direct files

| File | Responsibility and useful details |
| --- | --- |
| [ClientHttpUtils.java](ClientHttpUtils.java) | Jersey HTTP client/request helpers and API-key/user authorization header formatting. Methods: `buildJerseyClient`, `createRequest`, `invokeGetMethod`, `invokeDeleteMethod`, `invokePostMethod`, `buildAuthorization4ApiKey`, `buildAuthorization4UserName`. |

## Change guidance

- Keep endpoint paths, request/response representations, status codes, security context, and consuming HTTP stores aligned with the Jersey integration tests.

## Related project types imported here

| Type | Local consumers |
| --- | --- |
| [Util](../../../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/utils/Util.java) | `ClientHttpUtils` |
| [DragonRiderJacksonMapper](../../../../../../../../../dragon-rider-webapi/src/main/java/org/dragonrider/web/api/DragonRiderJacksonMapper.java) | `ClientHttpUtils` |
