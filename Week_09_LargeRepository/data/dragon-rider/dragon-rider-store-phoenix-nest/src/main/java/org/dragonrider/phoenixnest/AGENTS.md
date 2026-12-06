<!-- Hierarchical repository guide. Keep paths and responsibilities aligned with the source. -->
# Agent guide: dragon-rider/dragon-rider-store-phoenix-nest/src/main/java/org/dragonrider/phoenixnest

Backend connection, constants, mapping, or integration types. Redis/Jedis feature/property/audit storage and cache manager, with connection pooling and Sentinel support.

Parent context: [../AGENTS.md](../AGENTS.md). Owning module: [dragon-rider-store-phoenix-nest](../../../../../../AGENTS.md). Project overview: [architecture/build guide](../../../../../../../AGENTS.md).

This is a leaf directory; there are no child directories in the inspected snapshot.

## Direct files

| File | Responsibility and useful details |
| --- | --- |
| [package-info.java](package-info.java) | Package declaration/documentation; no executable class is declared. |
| [PhoenixNestConnection.java](PhoenixNestConnection.java) | Backend connection/client configuration and lifecycle support. Methods: `destroyPool`. 14 distinct public/protected method names in total. |
| [PhoenixNestContants.java](PhoenixNestContants.java) | Shared names, keys, schema fields, or configuration constants for this integration. |

## Change guidance

- Follow the existing module extension contracts and reuse its helpers/configuration. Related project types imported here are linked below.
