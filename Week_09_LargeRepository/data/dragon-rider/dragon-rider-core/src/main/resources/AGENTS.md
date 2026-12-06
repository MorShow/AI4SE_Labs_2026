<!-- Hierarchical repository guide. Keep paths and responsibilities aligned with the source. -->
# Agent guide: dragon-rider/dragon-rider-core/src/main/resources

Runtime XML configuration schemas and JDBC schema create/drop scripts for core stores.

Parent context: [../AGENTS.md](../AGENTS.md). Owning module: [dragon-rider-core](../../../AGENTS.md). Project overview: [architecture/build guide](../../../../AGENTS.md).

This is a leaf directory; there are no child directories in the inspected snapshot.

## Direct files

| File | Responsibility and useful details |
| --- | --- |
| [dragon-rider-1.2.0.xsd](dragon-rider-1.2.0.xsd) | XML configuration schema for namespace `http://www.dragon-rider.org/schema/dragon-rider`; synchronize parser/registration changes with schema changes. |
| [dragon-rider-1.3.0.xsd](dragon-rider-1.3.0.xsd) | XML configuration schema for namespace `http://www.dragon-rider.org/schema/dragon-rider`; synchronize parser/registration changes with schema changes. |
| [dragon-rider-1.4.0.xsd](dragon-rider-1.4.0.xsd) | XML configuration schema for namespace `http://www.dragon-rider.org/schema/dragon-rider`; synchronize parser/registration changes with schema changes. |
| [dragon-rider-1.5.xsd](dragon-rider-1.5.xsd) | XML configuration schema for namespace `http://www.dragon-rider.org/schema/dragon-rider`; synchronize parser/registration changes with schema changes. |
| [dragon-rider-1.6.xsd](dragon-rider-1.6.xsd) | XML configuration schema for namespace `http://www.dragon-rider.org/schema/dragon-rider`; synchronize parser/registration changes with schema changes. |
| [schema-ddl-db2.sql](schema-ddl-db2.sql) | SQL schema/query resource. Declared tables: `CONFIGURATION.FEATURES`, `CONFIGURATION.PROPERTIES`, `CONFIGURATION.CUSTOM_PROPERTIES`, `CONFIGURATION.ROLES`, `CONFIGURATION.AUDIT`. Check schema/table names against the associated query builder. |
| [schema-ddl.sql](schema-ddl.sql) | SQL schema/query resource. Declared tables: `DRAGONRIDER_FEATURES`, `DRAGONRIDER_ROLES`, `DRAGONRIDER_CUSTOM_PROPERTIES`, `DRAGONRIDER_PROPERTIES`, `DRAGONRIDER_AUDIT`. Check schema/table names against the associated query builder. |
| [schema-drop.sql](schema-drop.sql) | SQL schema/query resource. Contains schema teardown statements. Check schema/table names against the associated query builder. |

## Change guidance

- Keep runtime resource names, schema URLs, and Java consumer expectations aligned; resources are packaged on the module classpath.
