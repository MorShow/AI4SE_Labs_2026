<!-- Hierarchical repository guide. Keep paths and responsibilities aligned with the source. -->
# Agent guide: dragon-rider/dragon-rider-core/src/test/java/org/dragonrider/test/audit

Test package for audit event persistence, proxy publication, repository searches/statistics, and schema behavior in dragon-rider-core.

Parent context: [../AGENTS.md](../AGENTS.md). Owning module: [dragon-rider-core](../../../../../../../AGENTS.md). Project overview: [architecture/build guide](../../../../../../../../AGENTS.md).

This is a leaf directory; there are no child directories in the inspected snapshot.

## Direct files

| File | Responsibility and useful details |
| --- | --- |
| [AbstractEventRepositoryTest.java](AbstractEventRepositoryTest.java) | JUnit test class with 16 local @Test methods. Declaration: `public abstract class AbstractEventRepositoryTest`. Methods: `generateFeatureUsageEvent`, `generateRandomFeatureUsageEvent`, `populateRepository`, `initRepository`, `testSaveEventUnit`, `testSaveEventNull`, `testSaveAuditTrail`, `testPieChart`, `testFeatureUsageBarCharts`, `testFeatureUsageHitCount`. 21 distinct public/protected method names in total. |
| [AuditBeanTest.java](AuditBeanTest.java) | JUnit test class with 9 local @Test methods. Declaration: `public class AuditBeanTest`. Methods: `testMutableHitCount`, `testEventBuider`, `testAverageDuration`, `testEvents`, `testEventQueryDefinition`, `testBarChart`, `testPieChart`, `testSerie`, `testTimeSerieChart`. |
| [EventWorkerTest.java](EventWorkerTest.java) | JUnit test class with 4 local @Test methods. Declaration: `public class EventWorkerTest`. Methods: `testEventWorker`, `testEventWorkerCall`, `testErrorOnSubmitEventPublisher`, `testEventRejected`. |
| [InMemoryEventRepositoryTest.java](InMemoryEventRepositoryTest.java) | Test subclass or test support; inherited coverage may come from its superclass. Declaration: `public class InMemoryEventRepositoryTest extends AbstractEventRepositoryTest`. Methods: `initRepository`. |
| [PropertyStoreAuditProxyTest.java](PropertyStoreAuditProxyTest.java) | JUnit test class with 1 local @Test method. Declaration: `public class PropertyStoreAuditProxyTest extends AbstractPropertyStoreJunitTest`. Methods: `initPropertyStore`, `testCreateSchema`. |
| [RelicVaultAuditProxyTest.java](RelicVaultAuditProxyTest.java) | JUnit test class with 2 local @Test methods. Declaration: `public class RelicVaultAuditProxyTest extends CoreRelicVaultTestSupport`. Methods: `initStore`, `testCreateSchema`, `testImportFeatures`. |
| [SettlementLedgerSchemaTest.java](SettlementLedgerSchemaTest.java) | JUnit test class with 1 local @Test method. Declaration: `public class SettlementLedgerSchemaTest`. Methods: `initStore`, `tearDown`, `testCreateSchema`. 4 distinct public/protected method names in total. |
| [SettlementLedgerTest.java](SettlementLedgerTest.java) | Test subclass or test support; inherited coverage may come from its superclass. Declaration: `public class SettlementLedgerTest extends AbstractEventRepositoryTest`. Methods: `tearDown`, `initRepository`. 3 distinct public/protected method names in total. |
| [SettlementLedgerWithSchema.java](SettlementLedgerWithSchema.java) | JUnit test class with 1 local @Test method. Declaration: `public class SettlementLedgerWithSchema`. Methods: `tearDown`, `initRepository`, `testPeristance`. 4 distinct public/protected method names in total. |

## Change guidance

- Reuse the module test setup and shared contract superclasses; inspect inherited tests as well as local @Test methods.
- Keep referenced XML, SQL, properties, or backend fixtures aligned with test initialization. Integration naming and lifecycle are described in the module/project guides.

## Related project types imported here

| Type | Local consumers |
| --- | --- |
| [DragonRider](../../../../../../main/java/org/dragonrider/DragonRider.java) | `AuditBeanTest`, `PropertyStoreAuditProxyTest`, `RelicVaultAuditProxyTest` |
| [Event](../../../../../../main/java/org/dragonrider/audit/Event.java) | `AbstractEventRepositoryTest`, `AuditBeanTest`, `EventWorkerTest`, `SettlementLedgerWithSchema` |
| [EventBuilder](../../../../../../main/java/org/dragonrider/audit/EventBuilder.java) | `AuditBeanTest` |
| [EventConstants](../../../../../../main/java/org/dragonrider/audit/EventConstants.java) | `AbstractEventRepositoryTest`, `AuditBeanTest` |
| [EventPublisher](../../../../../../main/java/org/dragonrider/audit/EventPublisher.java) | `AbstractEventRepositoryTest`, `EventWorkerTest` |
| [EventQueryDefinition](../../../../../../main/java/org/dragonrider/audit/EventQueryDefinition.java) | `AbstractEventRepositoryTest`, `AuditBeanTest` |
| [EventRejectedExecutionHandler](../../../../../../main/java/org/dragonrider/audit/EventRejectedExecutionHandler.java) | `EventWorkerTest` |
| [EventSeries](../../../../../../main/java/org/dragonrider/audit/EventSeries.java) | `AbstractEventRepositoryTest`, `AuditBeanTest` |
| [EventWorker](../../../../../../main/java/org/dragonrider/audit/EventWorker.java) | `EventWorkerTest` |
| [MutableHitCount](../../../../../../main/java/org/dragonrider/audit/MutableHitCount.java) | `AbstractEventRepositoryTest`, `AuditBeanTest` |
| [BarChart](../../../../../../main/java/org/dragonrider/audit/chart/BarChart.java) | `AbstractEventRepositoryTest`, `AuditBeanTest` |
| [PieChart](../../../../../../main/java/org/dragonrider/audit/chart/PieChart.java) | `AuditBeanTest` |
| [Serie](../../../../../../main/java/org/dragonrider/audit/chart/Serie.java) | `AuditBeanTest` |
| [TimeSeriesChart](../../../../../../main/java/org/dragonrider/audit/chart/TimeSeriesChart.java) | `AbstractEventRepositoryTest`, `AuditBeanTest` |
| [PropertyStoreAuditProxy](../../../../../../main/java/org/dragonrider/audit/proxy/PropertyStoreAuditProxy.java) | `PropertyStoreAuditProxyTest` |
| [RelicVaultAuditProxy](../../../../../../main/java/org/dragonrider/audit/proxy/RelicVaultAuditProxy.java) | `RelicVaultAuditProxyTest` |
| [EventRepository](../../../../../../main/java/org/dragonrider/audit/repository/EventRepository.java) | `AbstractEventRepositoryTest`, `EventWorkerTest`, `InMemoryEventRepositoryTest`, `SettlementLedgerTest`, `SettlementLedgerWithSchema` |
| [InMemoryEventRepository](../../../../../../main/java/org/dragonrider/audit/repository/InMemoryEventRepository.java) | `EventWorkerTest`, `InMemoryEventRepositoryTest` |

Additional local dependencies are visible in the Java import lists.
