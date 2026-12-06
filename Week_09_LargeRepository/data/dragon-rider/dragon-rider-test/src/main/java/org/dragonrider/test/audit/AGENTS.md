<!-- Hierarchical repository guide. Keep paths and responsibilities aligned with the source. -->
# Agent guide: dragon-rider/dragon-rider-test/src/main/java/org/dragonrider/test/audit

Reusable audit repository contract tests for writes, searches, statistics, charts, and purges.

Parent context: [../AGENTS.md](../AGENTS.md). Owning module: [dragon-rider-test](../../../../../../../AGENTS.md). Project overview: [architecture/build guide](../../../../../../../../AGENTS.md).

This is a leaf directory; there are no child directories in the inspected snapshot.

## Direct files

| File | Responsibility and useful details |
| --- | --- |
| [EventRepositoryTestSupport.java](EventRepositoryTestSupport.java) | Published reusable JUnit contract suite. Declaration: `public abstract class EventRepositoryTestSupport`. Methods: `generateFeatureUsageEvent`, `generateRandomFeatureUsageEvent`, `populateRepository`, `initRepository`, `testSaveEventUnit`, `testSaveEventNull`, `testSaveAuditTrail`, `testFeatureUsageBarCharts`, `testFeatureUsageHitCount`, `testSearchFeatureUsageEvents`. 19 distinct public/protected method names in total. |

## Change guidance

- Follow the existing module extension contracts and reuse its helpers/configuration. Related project types imported here are linked below.

## Related project types imported here

| Type | Local consumers |
| --- | --- |
| [DragonRider](../../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/DragonRider.java) | `EventRepositoryTestSupport` |
| [Event](../../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/audit/Event.java) | `EventRepositoryTestSupport` |
| [EventConstants](../../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/audit/EventConstants.java) | `EventRepositoryTestSupport` |
| [EventPublisher](../../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/audit/EventPublisher.java) | `EventRepositoryTestSupport` |
| [EventQueryDefinition](../../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/audit/EventQueryDefinition.java) | `EventRepositoryTestSupport` |
| [EventSeries](../../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/audit/EventSeries.java) | `EventRepositoryTestSupport` |
| [MutableHitCount](../../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/audit/MutableHitCount.java) | `EventRepositoryTestSupport` |
| [BarChart](../../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/audit/chart/BarChart.java) | `EventRepositoryTestSupport` |
| [TimeSeriesChart](../../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/audit/chart/TimeSeriesChart.java) | `EventRepositoryTestSupport` |
| [EventRepository](../../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/audit/repository/EventRepository.java) | `EventRepositoryTestSupport` |
| [Feature](../../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/core/Feature.java) | `EventRepositoryTestSupport` |
| [InMemoryPropertyStore](../../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/property/store/InMemoryPropertyStore.java) | `EventRepositoryTestSupport` |
| [InMemoryRelicVault](../../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/store/InMemoryRelicVault.java) | `EventRepositoryTestSupport` |
| [Util](../../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/utils/Util.java) | `EventRepositoryTestSupport` |
