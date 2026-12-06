<!-- Hierarchical repository guide. Keep paths and responsibilities aligned with the source. -->
# Agent guide: dragon-rider/dragon-rider-core/src/main/java/org/dragonrider

Public DragonRider facade and the package map for the feature-toggle engine.

Parent context: [../AGENTS.md](../AGENTS.md). Owning module: [dragon-rider-core](../../../../../AGENTS.md). Project overview: [architecture/build guide](../../../../../../AGENTS.md).

## Immediate subdirectories

| Child guide | Responsibility | Original files below |
| --- | --- | ---: |
| [audit/](audit/AGENTS.md) | Audit event model, query filters, counters, asynchronous publisher/worker lifecycle, thread naming, and rejection handling. | 25 |
| [cache/](cache/AGENTS.md) | Feature/property caching contract, in-memory TTL entries, a dual-store proxy, and optional store-to-cache polling. | 7 |
| [conf/](conf/AGENTS.md) | XML configuration parsing/export, parsed feature/property containers, and parser error handling. | 4 |
| [core/](core/AGENTS.md) | Feature domain model and extension contracts: RelicVault persistence, ToggleDoctrine evaluation, and ToggleContext execution data. | 5 |
| [exception/](exception/AGENTS.md) | Domain exceptions for missing or duplicate features/properties/groups, invalid property types, and persistence/audit access failures. | 10 |
| [mapper/](mapper/AGENTS.md) | Generic storage conversion contracts specialized for features, properties, and events. | 5 |
| [property/](property/AGENTS.md) | Typed runtime properties, validation/fixed-value metadata, scalar conversions, and the EstateScroll string property. | 33 |
| [security/](security/AGENTS.md) | Authorization extension contract and shared serialization support; concrete Spring Security integration is a separate module. | 3 |
| [store/](store/AGENTS.md) | Abstract/in-memory feature stores, RelicLedger JDBC persistence, JDBC query/schema constants, and feature/event row conversion. | 12 |
| [strategy/](strategy/AGENTS.md) | Built-in client/server filtering, allow/deny lists, weighted selection, dark launch, and the shared RevolvingDoctrine strategy base class. | 17 |
| [utils/](utils/AGENTS.md) | Shared argument validation, I/O, JDBC, JSON, reflection mapping, time, optional-value, and Java constants source-generation helpers. | 9 |
| [web/](web/AGENTS.md) | Framework-neutral web API configuration, its builder, route/configuration constants, and the RuneProvider facade-supplier contract. | 5 |

## Direct files

| File | Responsibility and useful details |
| --- | --- |
| [DragonRider.java](DragonRider.java) | Public facade: feature evaluation, store access, schema creation, optional auto-creation, cache wrapping, and lazy audit setup. Methods: `check`, `checkOveridingStrategy`, `enable`, `enableGroup`, `disableGroup`, `createFeature`, `createProperty`, `disable`, `exist`, `importFeatures`. 55 distinct public/protected method names in total. Empty or null-only bodies include `setFileName`, `setAuthManager`; inspect whether they are intentional no-ops or unfinished operations. |
| [package-info.java](package-info.java) | Package declaration/documentation; no executable class is declared. |

## Change guidance

- Preserve feature-check ordering: enabled state, optional authorization, optional strategy evaluation, context update, then optional audit publication.
- Default stores are in memory; auto-creation and auditing are off by default. Schema creation is explicit via createSchema().
- Store getters perform lazy initialization; audit proxies and cache proxies alter the effective store chain. Follow their lifecycle before changing initialization.

## Related project types imported here

| Type | Local consumers |
| --- | --- |
| [EventBuilder](audit/EventBuilder.java) | `DragonRider` |
| [EventPublisher](audit/EventPublisher.java) | `DragonRider` |
| [PropertyStoreAuditProxy](audit/proxy/PropertyStoreAuditProxy.java) | `DragonRider` |
| [RelicVaultAuditProxy](audit/proxy/RelicVaultAuditProxy.java) | `DragonRider` |
| [EventRepository](audit/repository/EventRepository.java) | `DragonRider` |
| [InMemoryEventRepository](audit/repository/InMemoryEventRepository.java) | `DragonRider` |
| [DRAGONRIDERCacheManager](cache/DRAGONRIDERCacheManager.java) | `DragonRider` |
| [DragonRiderCacheProxy](cache/DragonRiderCacheProxy.java) | `DragonRider` |
| [XmlConfig](conf/XmlConfig.java) | `DragonRider` |
| [XmlParser](conf/XmlParser.java) | `DragonRider` |
| [Feature](core/Feature.java) | `DragonRider` |
| [RelicVault](core/RelicVault.java) | `DragonRider` |
| [ToggleContext](core/ToggleContext.java) | `DragonRider` |
| [ToggleDoctrine](core/ToggleDoctrine.java) | `DragonRider` |
| [FeatureNotFoundException](exception/FeatureNotFoundException.java) | `DragonRider` |
| [Property](property/Property.java) | `DragonRider` |
| [InMemoryPropertyStore](property/store/InMemoryPropertyStore.java) | `DragonRider` |
| [PropertyStore](property/store/PropertyStore.java) | `DragonRider` |

Additional local dependencies are visible in the Java import lists.

## Related test entry points

- [dragon-rider/dragon-rider-core/src/test/java/org/dragonrider/test/AbstractDragonRiderTest.java](../../../../test/java/org/dragonrider/test/AbstractDragonRiderTest.java).
- [dragon-rider/dragon-rider-core/src/test/java/org/dragonrider/test/AssertDragonRider.java](../../../../test/java/org/dragonrider/test/AssertDragonRider.java).
- [dragon-rider/dragon-rider-core/src/test/java/org/dragonrider/test/DragonRiderInitializationTest.java](../../../../test/java/org/dragonrider/test/DragonRiderInitializationTest.java).
- [dragon-rider/dragon-rider-core/src/test/java/org/dragonrider/test/DragonRiderTest.java](../../../../test/java/org/dragonrider/test/DragonRiderTest.java).
- [dragon-rider/dragon-rider-core/src/test/java/org/dragonrider/test/DragonRider_autocreate_multithreaded_Test.java](../../../../test/java/org/dragonrider/test/DragonRider_autocreate_multithreaded_Test.java).
- [dragon-rider/dragon-rider-core/src/test/java/org/dragonrider/test/TestConstantsDragonRider.java](../../../../test/java/org/dragonrider/test/TestConstantsDragonRider.java).
- [dragon-rider/dragon-rider-strategy-oracle-brew/src/test/java/org/dragonrider/oraclebrew/DragonRiderOracleBrewDRLFilesXml.java](../../../../../../dragon-rider-strategy-oracle-brew/src/test/java/org/dragonrider/oraclebrew/DragonRiderOracleBrewDRLFilesXml.java).
- [dragon-rider/dragon-rider-strategy-oracle-brew/src/test/java/org/dragonrider/oraclebrew/DragonRiderOracleBrewKBaseProgrammatic.java](../../../../../../dragon-rider-strategy-oracle-brew/src/test/java/org/dragonrider/oraclebrew/DragonRiderOracleBrewKBaseProgrammatic.java).

Further tests reference these types; search the source names and inspect inherited contract suites for complete coverage.
