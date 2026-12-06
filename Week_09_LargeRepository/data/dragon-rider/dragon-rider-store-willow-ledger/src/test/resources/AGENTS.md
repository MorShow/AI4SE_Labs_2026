<!-- Hierarchical repository guide. Keep paths and responsibilities aligned with the source. -->
# Agent guide: dragon-rider/dragon-rider-store-willow-ledger/src/test/resources

Test classpath fixtures for dragon-rider-store-willow-ledger: configuration, datasets, and any local backend/schema setup used by its Java tests.

Parent context: [../AGENTS.md](../AGENTS.md). Owning module: [dragon-rider-store-willow-ledger](../../../AGENTS.md). Project overview: [architecture/build guide](../../../../AGENTS.md).

This is a leaf directory; there are no child directories in the inspected snapshot.

## Direct files

| File | Responsibility and useful details |
| --- | --- |
| [applicationContext-jdbc-test.xml](applicationContext-jdbc-test.xml) | Spring bean-wiring fixture: `dragon-rider`, `dbStore`, `transactionManager`. |
| [ddl-prefix-data.sql](ddl-prefix-data.sql) | SQL test dataset/schema fixture. Exercises configurable table prefixes. |
| [ddl-prefix-schema.sql](ddl-prefix-schema.sql) | SQL test dataset/schema fixture. Declared tables: `T_DRAGONRIDER_FEATURES_01`, `T_DRAGONRIDER_ROLES_01`, `T_DRAGONRIDER_CUSTOM_PROPERTIES_01`, `T_DRAGONRIDER_PROPERTIES_01`, `T_DRAGONRIDER_AUDIT_01`. Exercises configurable table prefixes. |
| [ff-store.sql](ff-store.sql) | SQL test dataset/schema fixture. |
| [schemanamed-ff-store.sql](schemanamed-ff-store.sql) | SQL test dataset/schema fixture. Check schema/table names against the associated query builder. |

## Change guidance

- Reuse the module test setup and shared contract superclasses; inspect inherited tests as well as local @Test methods.
- Keep referenced XML, SQL, properties, or backend fixtures aligned with test initialization. Integration naming and lifecycle are described in the module/project guides.
