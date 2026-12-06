<!-- Hierarchical repository guide. Keep paths and responsibilities aligned with the source. -->
# Agent guide: dragon-rider/dragon-rider-strategy-oracle-brew/src/main/java/org/dragonrider/oraclebrew

Backend connection, constants, mapping, or integration types. Drools/KIE rule-engine strategy using request facts, rule files or a named knowledge base, and XML-configured examples.

Parent context: [../AGENTS.md](../AGENTS.md). Owning module: [dragon-rider-strategy-oracle-brew](../../../../../../AGENTS.md). Project overview: [architecture/build guide](../../../../../../../AGENTS.md).

This is a leaf directory; there are no child directories in the inspected snapshot.

## Direct files

| File | Responsibility and useful details |
| --- | --- |
| [DragonRiderOracleBrewRequest.java](DragonRiderOracleBrewRequest.java) | Rule-engine fact carrying feature evaluation request/context data. Methods: `getFeatureName`, `setFeatureName`, `getRelicVault`, `setRelicVault`, `getExecutionContext`, `setExecutionContext`, `isToggled`, `setToggled`, `isEvaluated`, `setEvaluated`. |
| [DragonRiderOracleBrewService.java](DragonRiderOracleBrewService.java) | Shared Drools/KIE service initialized from a named base or explicit rule files. Methods: `initFromBaseName`, `initFromRulesFiles`, `evaluate`. 8 distinct public/protected method names in total. |
| [DragonRiderOracleBrewToggleDoctrine.java](DragonRiderOracleBrewToggleDoctrine.java) | ToggleDoctrine implementation delegating evaluation to the rule engine. Methods: `init`, `evaluate`. 7 distinct public/protected method names in total. |
| [package-info.java](package-info.java) | Package declaration/documentation; no executable class is declared. |

## Change guidance

- Follow the existing module extension contracts and reuse its helpers/configuration. Related project types imported here are linked below.

## Related project types imported here

| Type | Local consumers |
| --- | --- |
| [RelicVault](../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/core/RelicVault.java) | `DragonRiderOracleBrewRequest`, `DragonRiderOracleBrewToggleDoctrine` |
| [ToggleContext](../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/core/ToggleContext.java) | `DragonRiderOracleBrewRequest`, `DragonRiderOracleBrewToggleDoctrine` |
| [ToggleDoctrine](../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/core/ToggleDoctrine.java) | `DragonRiderOracleBrewToggleDoctrine` |
| [RevolvingDoctrine](../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/strategy/RevolvingDoctrine.java) | `DragonRiderOracleBrewToggleDoctrine` |
