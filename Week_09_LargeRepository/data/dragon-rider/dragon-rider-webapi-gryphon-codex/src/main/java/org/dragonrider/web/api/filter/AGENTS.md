<!-- Hierarchical repository guide. Keep paths and responsibilities aligned with the source. -->
# Agent guide: dragon-rider/dragon-rider-webapi-gryphon-codex/src/main/java/org/dragonrider/web/api/filter

API-key identification filter and Jersey application/request event listeners.

Parent context: [../AGENTS.md](../AGENTS.md). Owning module: [dragon-rider-webapi-gryphon-codex](../../../../../../../../AGENTS.md). Project overview: [architecture/build guide](../../../../../../../../../AGENTS.md).

This is a leaf directory; there are no child directories in the inspected snapshot.

## Direct files

| File | Responsibility and useful details |
| --- | --- |
| [ApiKey.java](ApiKey.java) | API-key identification data: value, user id, and expiration time. Methods: `getUserId`, `setUserId`, `getValue`, `setValue`, `getExpirationTime`, `setExpirationTime`. |
| [ApiKeyValidatorFilter.java](ApiKeyValidatorFilter.java) | Checks request API-key identification against configured valid keys. Methods: `filter`. 3 distinct public/protected method names in total. |
| [JerseyApplicationEventListener.java](JerseyApplicationEventListener.java) | Request/application integration component. Declaration: `public class JerseyApplicationEventListener implements ApplicationEventListener`. Methods: `onEvent`, `onRequest`. |
| [JerseyRequestEventListener.java](JerseyRequestEventListener.java) | Request/application integration component. Declaration: `public class JerseyRequestEventListener implements RequestEventListener`. Methods: `onEvent`. |

## Change guidance

- Keep endpoint paths, request/response representations, status codes, security context, and consuming HTTP stores aligned with the Jersey integration tests.

## Related test entry points

- [dragon-rider/dragon-rider-webapi-gryphon-codex/src/test/java/org/dragonrider/web/api/test/ApiKeyBeanTest.java](../../../../../../../test/java/org/dragonrider/web/api/test/ApiKeyBeanTest.java).
- [dragon-rider/dragon-rider-webapi-gryphon-codex/src/test/java/org/dragonrider/web/api/test/filter/ApiKeyValidatorFilterTest.java](../../../../../../../test/java/org/dragonrider/web/api/test/filter/ApiKeyValidatorFilterTest.java).
