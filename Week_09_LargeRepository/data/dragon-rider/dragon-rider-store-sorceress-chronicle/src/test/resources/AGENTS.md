<!-- Hierarchical repository guide. Keep paths and responsibilities aligned with the source. -->
# Agent guide: dragon-rider/dragon-rider-store-sorceress-chronicle/src/test/resources

Test classpath fixtures for dragon-rider-store-sorceress-chronicle: configuration, datasets, and any local backend/schema setup used by its Java tests.

Parent context: [../AGENTS.md](../AGENTS.md). Owning module: [dragon-rider-store-sorceress-chronicle](../../../AGENTS.md). Project overview: [architecture/build guide](../../../../AGENTS.md).

This is a leaf directory; there are no child directories in the inspected snapshot.

## Direct files

| File | Responsibility and useful details |
| --- | --- |
| [dragon-rider.xml](dragon-rider.xml) | XML test/configuration fixture with root element `features`. |
| [sorceress-chronicle-test-queries.sql](sorceress-chronicle-test-queries.sql) | Cassandra CQL test dataset/schema fixture. Declared tables: `latest_temperatures`. |

## Change guidance

- Reuse the module test setup and shared contract superclasses; inspect inherited tests as well as local @Test methods.
- Keep referenced XML, SQL, properties, or backend fixtures aligned with test initialization. Integration naming and lifecycle are described in the module/project guides.
