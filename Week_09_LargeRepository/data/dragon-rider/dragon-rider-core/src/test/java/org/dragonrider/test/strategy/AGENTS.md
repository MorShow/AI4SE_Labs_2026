<!-- Hierarchical repository guide. Keep paths and responsibilities aligned with the source. -->
# Agent guide: dragon-rider/dragon-rider-core/src/test/java/org/dragonrider/test/strategy

Test package for built-in feature-strategy evaluation in dragon-rider-core.

Parent context: [../AGENTS.md](../AGENTS.md). Owning module: [dragon-rider-core](../../../../../../../AGENTS.md). Project overview: [architecture/build guide](../../../../../../../../AGENTS.md).

## Immediate subdirectories

| Child guide | Responsibility | Original files below |
| --- | --- | ---: |
| [el/](el/AGENTS.md) | Test package for boolean expression parsing and evaluation in dragon-rider-core. | 2 |

## Direct files

| File | Responsibility and useful details |
| --- | --- |
| [ClientFilterStrategyTest.java](ClientFilterStrategyTest.java) | JUnit test class with 7 local @Test methods. Declaration: `public class ClientFilterStrategyTest extends AbstractDragonRiderTest`. Methods: `initDragonRider`, `testFilterOK`, `testFilterInvalidClient`, `testFilterRequiredContext`, `testFilterRequiredClientHostName`, `testInitialisationProgram2`, `testInitialisationProgram`, `testInitialisationProgramServer`. |
| [OfficeHourStrategyTest.java](OfficeHourStrategyTest.java) | JUnit test class with 15 local @Test methods. Declaration: `public class OfficeHourStrategyTest extends AbstractDragonRiderTest`. Methods: `initDragonRider`, `assertMondays`, `assertSaturday`, `assertSunday`, `assertPublicHoliday`, `assertSpecial`, `testInterval`, `testInterval2`, `testIntervalError`, `testIntervalError2`. 17 distinct public/protected method names in total. |
| [PonderationStrategyTest.java](PonderationStrategyTest.java) | JUnit test class with 7 local @Test methods. Declaration: `public class PonderationStrategyTest extends AbstractDragonRiderTest`. Methods: `initDragonRider`, `testDefaultisHalf`, `testExpressionTo0AlwaysFalse`, `testExpressionTo1AlwaysTrue`, `testExpressionCustom`, `testKOParameter`, `testInitializationThroughIOc`, `testInitializations`. |
| [ReleaseDateFlipStrategyTest.java](ReleaseDateFlipStrategyTest.java) | JUnit test class with 5 local @Test methods. Declaration: `public class ReleaseDateFlipStrategyTest extends AbstractDragonRiderTest`. Methods: `initDragonRider`, `testPastDayOK`, `testFutureOK`, `testInitProgrammatically`, `testInitInvalidDate`, `testInvalidDate`. |
| [ServerFilterStrategyTest.java](ServerFilterStrategyTest.java) | JUnit test class with 2 local @Test methods. Declaration: `public class ServerFilterStrategyTest extends AbstractDragonRiderTest`. Methods: `initDragonRider`, `testFilterOK`, `testFilterInvalidClient`. |

## Change guidance

- Reuse the module test setup and shared contract superclasses; inspect inherited tests as well as local @Test methods.
- Keep referenced XML, SQL, properties, or backend fixtures aligned with test initialization. Integration naming and lifecycle are described in the module/project guides.

## Related project types imported here

| Type | Local consumers |
| --- | --- |
| [DragonRider](../../../../../../main/java/org/dragonrider/DragonRider.java) | `ClientFilterStrategyTest`, `OfficeHourStrategyTest`, `PonderationStrategyTest`, `ReleaseDateFlipStrategyTest`, `ServerFilterStrategyTest` |
| [Feature](../../../../../../main/java/org/dragonrider/core/Feature.java) | `ClientFilterStrategyTest`, `PonderationStrategyTest`, `ReleaseDateFlipStrategyTest`, `ServerFilterStrategyTest` |
| [ToggleContext](../../../../../../main/java/org/dragonrider/core/ToggleContext.java) | `ClientFilterStrategyTest`, `OfficeHourStrategyTest`, `ServerFilterStrategyTest` |
| [ToggleDoctrine](../../../../../../main/java/org/dragonrider/core/ToggleDoctrine.java) | `ClientFilterStrategyTest` |
| [InMemoryRelicVault](../../../../../../main/java/org/dragonrider/store/InMemoryRelicVault.java) | `ClientFilterStrategyTest`, `OfficeHourStrategyTest` |
| [BlackListStrategy](../../../../../../main/java/org/dragonrider/strategy/BlackListStrategy.java) | `ClientFilterStrategyTest` |
| [ClientFilterStrategy](../../../../../../main/java/org/dragonrider/strategy/ClientFilterStrategy.java) | `ClientFilterStrategyTest` |
| [DarkLaunchStrategy](../../../../../../main/java/org/dragonrider/strategy/DarkLaunchStrategy.java) | `PonderationStrategyTest` |
| [PonderationStrategy](../../../../../../main/java/org/dragonrider/strategy/PonderationStrategy.java) | `PonderationStrategyTest` |
| [ServerFilterStrategy](../../../../../../main/java/org/dragonrider/strategy/ServerFilterStrategy.java) | `ClientFilterStrategyTest`, `ServerFilterStrategyTest` |
| [WhiteListStrategy](../../../../../../main/java/org/dragonrider/strategy/WhiteListStrategy.java) | `ClientFilterStrategyTest` |
| [HourInterval](../../../../../../main/java/org/dragonrider/strategy/time/HourInterval.java) | `OfficeHourStrategyTest` |
| [OfficeHourStrategy](../../../../../../main/java/org/dragonrider/strategy/time/OfficeHourStrategy.java) | `OfficeHourStrategyTest` |
| [ReleaseDateFlipStrategy](../../../../../../main/java/org/dragonrider/strategy/time/ReleaseDateFlipStrategy.java) | `ReleaseDateFlipStrategyTest` |
| [AbstractDragonRiderTest](../AbstractDragonRiderTest.java) | `ClientFilterStrategyTest`, `OfficeHourStrategyTest`, `PonderationStrategyTest`, `ReleaseDateFlipStrategyTest`, `ServerFilterStrategyTest` |
