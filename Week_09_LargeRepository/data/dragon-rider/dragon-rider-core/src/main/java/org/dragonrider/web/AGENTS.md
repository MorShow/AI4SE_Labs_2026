<!-- Hierarchical repository guide. Keep paths and responsibilities aligned with the source. -->
# Agent guide: dragon-rider/dragon-rider-core/src/main/java/org/dragonrider/web

Framework-neutral web API configuration, its builder, route/configuration constants, and the RuneProvider facade-supplier contract.

Parent context: [../AGENTS.md](../AGENTS.md). Owning module: [dragon-rider-core](../../../../../../AGENTS.md). Project overview: [architecture/build guide](../../../../../../../AGENTS.md).

This is a leaf directory; there are no child directories in the inspected snapshot.

## Direct files

| File | Responsibility and useful details |
| --- | --- |
| [ApiConfig.java](ApiConfig.java) | Web API runtime configuration and RuneProvider implementation. Methods: `createUser`, `createApiKey`. 27 distinct public/protected method names in total. |
| [ApiConfigBuilder.java](ApiConfigBuilder.java) | Builder for web API configuration flags and security-related settings. Methods: `build`, `documentation`, `withDocumentation`, `withoutDocumentation`, `authenticate`, `withAuthentication`, `withoutAuthentication`, `autorize`, `withAutorization`, `withoutAutorization`. 15 distinct public/protected method names in total. |
| [DragonRiderWebConstants.java](DragonRiderWebConstants.java) | Shared names, keys, schema fields, or configuration constants for this integration. |
| [package-info.java](package-info.java) | Package declaration/documentation; no executable class is declared. |
| [RuneProvider.java](RuneProvider.java) | Supplies a DragonRider instance to web integrations. |

## Change guidance

- Follow the existing module extension contracts and reuse its helpers/configuration. Related project types imported here are linked below.

## Related project types imported here

| Type | Local consumers |
| --- | --- |
| [DragonRider](../DragonRider.java) | `ApiConfig`, `ApiConfigBuilder`, `RuneProvider` |

## Related test entry points

- [dragon-rider/dragon-rider-core/src/test/java/org/dragonrider/test/web/ApiConfigTest.java](../../../../../test/java/org/dragonrider/test/web/ApiConfigTest.java).
