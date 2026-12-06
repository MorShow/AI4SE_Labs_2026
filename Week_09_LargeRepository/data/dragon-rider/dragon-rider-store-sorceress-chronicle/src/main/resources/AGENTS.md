<!-- Hierarchical repository guide. Keep paths and responsibilities aligned with the source. -->
# Agent guide: dragon-rider/dragon-rider-store-sorceress-chronicle/src/main/resources

Cassandra CQL schema definition supplied with the partial backend integration.

Parent context: [../AGENTS.md](../AGENTS.md). Owning module: [dragon-rider-store-sorceress-chronicle](../../../AGENTS.md). Project overview: [architecture/build guide](../../../../AGENTS.md).

This is a leaf directory; there are no child directories in the inspected snapshot.

## Direct files

| File | Responsibility and useful details |
| --- | --- |
| [ddl-create.-cql.sql](ddl-create.-cql.sql) | Cassandra CQL schema/query resource. Declared tables: `Feature`, `dragon-rider.features`, `properties`, `dragon-rider.properties`, `audit`, `dragon-rider.audit`. |

## Change guidance

- Keep runtime resource names, schema URLs, and Java consumer expectations aligned; resources are packaged on the module classpath.
