<!-- Hierarchical repository guide. Keep paths and responsibilities aligned with the source. -->
# Agent guide: dragon-rider/dragon-rider-core/src/main/java/org/dragonrider/audit/repository

Audit repository contract, shared chart aggregation, in-memory storage, and SettlementLedger JDBC persistence.

Parent context: [../AGENTS.md](../AGENTS.md). Owning module: [dragon-rider-core](../../../../../../../AGENTS.md). Project overview: [architecture/build guide](../../../../../../../../AGENTS.md).

This is a leaf directory; there are no child directories in the inspected snapshot.

## Direct files

| File | Responsibility and useful details |
| --- | --- |
| [AbstractEventRepository.java](AbstractEventRepository.java) | Shared event-repository chart/aggregation and serialization support. Methods: `renderPieChartGradient`, `renderPieChartRainBow`, `renderBarChartRainbow`, `renderBarChartGradient`, `orderBarDecrecent`, `compare`. 20 distinct public/protected method names in total. |
| [EventRepository.java](EventRepository.java) | Audit persistence and monitoring contract for events, history, hit counts, charts, and purges. |
| [InMemoryEventRepository.java](InMemoryEventRepository.java) | In-memory event repository with bounded event storage, querying, purging, and usage statistics. Methods: `createSchema`, `saveEvent`, `purgeAuditTrail`, `purgeFeatureUsage`, `searchFeatureUsageEvents`. 12 distinct public/protected method names in total. |
| [package-info.java](package-info.java) | Package declaration/documentation; no executable class is declared. |
| [SettlementLedger.java](SettlementLedger.java) | Core JDBC audit repository with event writes, searches, purges, and aggregations. Methods: `createSchema`, `saveEvent`, `purgeAuditTrail`, `purgeFeatureUsage`, `searchFeatureUsageEvents`. 16 distinct public/protected method names in total. Source includes TODO/FIXME notes. |

## Change guidance

- Keep event action/type names, query time ranges, and repository aggregation semantics aligned. Preserve asynchronous publisher shutdown behavior when changing lifecycle code.

## Related project types imported here

| Type | Local consumers |
| --- | --- |
| [Event](../Event.java) | `AbstractEventRepository`, `EventRepository`, `InMemoryEventRepository`, `SettlementLedger` |
| [EventConstants](../EventConstants.java) | `InMemoryEventRepository` |
| [EventQueryDefinition](../EventQueryDefinition.java) | `AbstractEventRepository`, `EventRepository`, `InMemoryEventRepository`, `SettlementLedger` |
| [EventSeries](../EventSeries.java) | `EventRepository`, `InMemoryEventRepository`, `SettlementLedger` |
| [MutableHitCount](../MutableHitCount.java) | `AbstractEventRepository`, `EventRepository`, `InMemoryEventRepository`, `SettlementLedger` |
| [BarChart](../chart/BarChart.java) | `AbstractEventRepository`, `EventRepository` |
| [PieChart](../chart/PieChart.java) | `AbstractEventRepository`, `EventRepository` |
| [Serie](../chart/Serie.java) | `AbstractEventRepository`, `InMemoryEventRepository` |
| [TimeSeriesChart](../chart/TimeSeriesChart.java) | `EventRepository`, `InMemoryEventRepository`, `SettlementLedger` |
| [AuditAccessException](../../exception/AuditAccessException.java) | `SettlementLedger` |
| [FeatureAccessException](../../exception/FeatureAccessException.java) | `SettlementLedger` |
| [JdbcEventMapper](../../store/JdbcEventMapper.java) | `SettlementLedger` |
| [JdbcQueryBuilder](../../store/JdbcQueryBuilder.java) | `SettlementLedger` |
| [MappingUtil](../../utils/MappingUtil.java) | `SettlementLedger` |
| [Util](../../utils/Util.java) | `AbstractEventRepository`, `InMemoryEventRepository`, `SettlementLedger` |

## Related test entry points

- [dragon-rider/dragon-rider-core/src/test/java/org/dragonrider/test/audit/AbstractEventRepositoryTest.java](../../../../../../test/java/org/dragonrider/test/audit/AbstractEventRepositoryTest.java).
- [dragon-rider/dragon-rider-core/src/test/java/org/dragonrider/test/audit/InMemoryEventRepositoryTest.java](../../../../../../test/java/org/dragonrider/test/audit/InMemoryEventRepositoryTest.java).
- [dragon-rider/dragon-rider-core/src/test/java/org/dragonrider/test/audit/SettlementLedgerSchemaTest.java](../../../../../../test/java/org/dragonrider/test/audit/SettlementLedgerSchemaTest.java).
- [dragon-rider/dragon-rider-core/src/test/java/org/dragonrider/test/audit/SettlementLedgerTest.java](../../../../../../test/java/org/dragonrider/test/audit/SettlementLedgerTest.java).
- [dragon-rider/dragon-rider-core/src/test/java/org/dragonrider/test/audit/SettlementLedgerWithSchema.java](../../../../../../test/java/org/dragonrider/test/audit/SettlementLedgerWithSchema.java).
- [dragon-rider/dragon-rider-citadel-watch/src/test/java/org/dragonrider/citadelwatch/client/EventRepositoryCitadelWatchClientTest.java](../../../../../../../../dragon-rider-citadel-watch/src/test/java/org/dragonrider/citadelwatch/client/EventRepositoryCitadelWatchClientTest.java).
- [dragon-rider/dragon-rider-store-goblin-vault/src/test/java/org/dragonrider/goblinvault/EventRepositoryGoblinVaultTest.java](../../../../../../../../dragon-rider-store-goblin-vault/src/test/java/org/dragonrider/goblinvault/EventRepositoryGoblinVaultTest.java).
- [dragon-rider/dragon-rider-store-phoenix-nest/src/test/java/org/dragonrider/store/it/EventRepositoryTestIT.java](../../../../../../../../dragon-rider-store-phoenix-nest/src/test/java/org/dragonrider/store/it/EventRepositoryTestIT.java).

Further tests reference these types; search the source names and inspect inherited contract suites for complete coverage.
