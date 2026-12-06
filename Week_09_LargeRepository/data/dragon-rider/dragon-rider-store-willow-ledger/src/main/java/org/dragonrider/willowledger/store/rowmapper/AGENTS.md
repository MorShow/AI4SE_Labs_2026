<!-- Hierarchical repository guide. Keep paths and responsibilities aligned with the source. -->
# Agent guide: dragon-rider/dragon-rider-store-willow-ledger/src/main/java/org/dragonrider/willowledger/store/rowmapper

JdbcTemplate ResultSet conversion for features, roles, custom properties, audit events, and hit counts.

Parent context: [../AGENTS.md](../AGENTS.md). Owning module: [dragon-rider-store-willow-ledger](../../../../../../../../AGENTS.md). Project overview: [architecture/build guide](../../../../../../../../../AGENTS.md).

This is a leaf directory; there are no child directories in the inspected snapshot.

## Direct files

| File | Responsibility and useful details |
| --- | --- |
| [CustomPropertyRowMapper.java](CustomPropertyRowMapper.java) | Spring JDBC row-to-domain conversion. Declaration: `public class CustomPropertyRowMapper extends JdbcPropertyMapper implements RowMapper<Property<?>>`. Methods: `mapRow`. |
| [EventRowMapper.java](EventRowMapper.java) | Spring JDBC row-to-domain conversion. Declaration: `public class EventRowMapper extends JdbcEventMapper implements RowMapper<Event>`. Methods: `mapRow`. |
| [FeatureRowMapper.java](FeatureRowMapper.java) | Spring JDBC row-to-domain conversion. Declaration: `public class FeatureRowMapper implements RowMapper<Feature>`. Methods: `mapRow`. |
| [HitCountRowMapper.java](HitCountRowMapper.java) | Spring JDBC row-to-domain conversion. Declaration: `public class HitCountRowMapper implements RowMapper<HitCountDto>`. Methods: `mapRow`. |
| [package-info.java](package-info.java) | Package declaration/documentation; no executable class is declared. |
| [RoleRowMapper.java](RoleRowMapper.java) | Spring JDBC row-to-domain conversion. Declaration: `public class RoleRowMapper implements RowMapper<Integer>`. Methods: `mapRow`. 2 distinct public/protected method names in total. |

## Change guidance

- Preserve the core persistence contract and representation shape for feature permissions, groups, strategies, and custom properties.
- Use existing adapter contract suites from dragon-rider-test. Inspect stub/null-return paths before relying on an operation.

## Related project types imported here

| Type | Local consumers |
| --- | --- |
| [Event](../../../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/audit/Event.java) | `EventRowMapper` |
| [MutableHitCount](../../../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/audit/MutableHitCount.java) | `HitCountRowMapper` |
| [Feature](../../../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/core/Feature.java) | `FeatureRowMapper` |
| [ToggleDoctrine](../../../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/core/ToggleDoctrine.java) | `FeatureRowMapper` |
| [EstateScroll](../../../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/property/EstateScroll.java) | `CustomPropertyRowMapper` |
| [Property](../../../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/property/Property.java) | `CustomPropertyRowMapper` |
| [JdbcPropertyMapper](../../../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/property/store/JdbcPropertyMapper.java) | `CustomPropertyRowMapper` |
| [JdbcEventMapper](../../../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/store/JdbcEventMapper.java) | `EventRowMapper` |
| [MappingUtil](../../../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/utils/MappingUtil.java) | `FeatureRowMapper` |
| [HitCountDto](../dto/HitCountDto.java) | `HitCountRowMapper` |
