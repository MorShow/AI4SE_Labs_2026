<!-- Hierarchical repository guide. Keep paths and responsibilities aligned with the source. -->
# Agent guide: dragon-rider/dragon-rider-core/src/main/java/org/dragonrider/audit

Audit event model, query filters, counters, asynchronous publisher/worker lifecycle, thread naming, and rejection handling.

Parent context: [../AGENTS.md](../AGENTS.md). Owning module: [dragon-rider-core](../../../../../../AGENTS.md). Project overview: [architecture/build guide](../../../../../../../AGENTS.md).

## Immediate subdirectories

| Child guide | Responsibility | Original files below |
| --- | --- | ---: |
| [chart/](chart/AGENTS.md) | Chart representation objects for bar, pie, and time-series monitoring results. | 6 |
| [proxy/](proxy/AGENTS.md) | Feature/property store decorators that publish audit events around delegated operations. | 3 |
| [repository/](repository/AGENTS.md) | Audit repository contract, shared chart aggregation, in-memory storage, and SettlementLedger JDBC persistence. | 5 |

## Direct files

| File | Responsibility and useful details |
| --- | --- |
| [Event.java](Event.java) | Serializable, comparable audit event carrying identity, time, source, user, action, duration, and custom metadata. Methods: `toJson`, `put`, `compareTo`. 28 distinct public/protected method names in total. |
| [EventBuilder.java](EventBuilder.java) | Builds event metadata from the facade, target feature/group/property, action, and duration. Methods: `feature`, `group`, `property`, `action`, `duration`, `type`, `value`, `name`, `build`. |
| [EventConstants.java](EventConstants.java) | Shared names, keys, schema fields, or configuration constants for this integration. |
| [EventPublisher.java](EventPublisher.java) | Submits audit events to asynchronous workers backed by an event repository. Methods: `publish`, `stop`. 4 distinct public/protected method names in total. Empty or null-only bodies include `catch`; inspect whether they are intentional no-ops or unfinished operations. |
| [EventQueryDefinition.java](EventQueryDefinition.java) | Time-range and event-attribute filters used by repository searches and monitoring. Methods: `addFilterName`, `addFilterAction`, `addFilterSource`, `addFilterHost`, `match`, `matchAction`, `matchSource`, `matchHost`, `matchName`. 29 distinct public/protected method names in total. |
| [EventRejectedExecutionHandler.java](EventRejectedExecutionHandler.java) | Handles rejected asynchronous audit-publisher tasks, including retry/wait behavior. Methods: `rejectedExecution`, `waitInSeconds`. 4 distinct public/protected method names in total. |
| [EventSeries.java](EventSeries.java) | Event collection with duration aggregation support. Methods: `add`. 2 distinct public/protected method names in total. |
| [EventWorker.java](EventWorker.java) | Callable that saves a single audit event to the configured repository. Methods: `call`. 3 distinct public/protected method names in total. |
| [MutableHitCount.java](MutableHitCount.java) | Mutable counter used for repository usage aggregations. Methods: `inc`, `incBy`. 4 distinct public/protected method names in total. |
| [package-info.java](package-info.java) | Package declaration/documentation; no executable class is declared. |
| [PublisherThreadFactory.java](PublisherThreadFactory.java) | Creates named worker threads for audit publication. Methods: `newThread`. |

## Change guidance

- Keep event action/type names, query time ranges, and repository aggregation semantics aligned. Preserve asynchronous publisher shutdown behavior when changing lifecycle code.

## Related project types imported here

| Type | Local consumers |
| --- | --- |
| [DragonRider](../DragonRider.java) | `EventBuilder` |
| [EventRepository](repository/EventRepository.java) | `EventPublisher`, `EventWorker` |
| [InMemoryEventRepository](repository/InMemoryEventRepository.java) | `EventPublisher` |
| [IOUtil](../utils/IOUtil.java) | `Event` |
| [TimeUtils](../utils/TimeUtils.java) | `EventQueryDefinition` |
| [Util](../utils/Util.java) | `EventQueryDefinition` |

## Related test entry points

- [dragon-rider/dragon-rider-core/src/test/java/org/dragonrider/test/audit/AbstractEventRepositoryTest.java](../../../../../test/java/org/dragonrider/test/audit/AbstractEventRepositoryTest.java).
- [dragon-rider/dragon-rider-core/src/test/java/org/dragonrider/test/audit/EventWorkerTest.java](../../../../../test/java/org/dragonrider/test/audit/EventWorkerTest.java).
- [dragon-rider/dragon-rider-core/src/test/java/org/dragonrider/test/audit/InMemoryEventRepositoryTest.java](../../../../../test/java/org/dragonrider/test/audit/InMemoryEventRepositoryTest.java).
- [dragon-rider/dragon-rider-citadel-watch/src/test/java/org/dragonrider/citadelwatch/client/EventRepositoryCitadelWatchClientTest.java](../../../../../../../dragon-rider-citadel-watch/src/test/java/org/dragonrider/citadelwatch/client/EventRepositoryCitadelWatchClientTest.java).
- [dragon-rider/dragon-rider-store-dragon-hoard/src/test/java/org/dragonrider/dragonhoard/store/EventStoreDragonHoardTest.java](../../../../../../../dragon-rider-store-dragon-hoard/src/test/java/org/dragonrider/dragonhoard/store/EventStoreDragonHoardTest.java).
- [dragon-rider/dragon-rider-store-goblin-vault/src/test/java/org/dragonrider/goblinvault/EventRepositoryGoblinVaultTest.java](../../../../../../../dragon-rider-store-goblin-vault/src/test/java/org/dragonrider/goblinvault/EventRepositoryGoblinVaultTest.java).
- [dragon-rider/dragon-rider-store-phoenix-nest/src/test/java/org/dragonrider/store/it/EventRepositoryTestIT.java](../../../../../../../dragon-rider-store-phoenix-nest/src/test/java/org/dragonrider/store/it/EventRepositoryTestIT.java).
- [dragon-rider/dragon-rider-store-willow-ledger/src/test/java/org/dragonrider/test/store/WillowLedgerEventRepositoryTest.java](../../../../../../../dragon-rider-store-willow-ledger/src/test/java/org/dragonrider/test/store/WillowLedgerEventRepositoryTest.java).

Further tests reference these types; search the source names and inspect inherited contract suites for complete coverage.
