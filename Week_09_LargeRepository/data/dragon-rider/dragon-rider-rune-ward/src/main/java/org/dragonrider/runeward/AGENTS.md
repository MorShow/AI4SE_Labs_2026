<!-- Hierarchical repository guide. Keep paths and responsibilities aligned with the source. -->
# Agent guide: dragon-rider/dragon-rider-rune-ward/src/main/java/org/dragonrider/runeward

Flip annotation, feature advisor, auto-proxy creation, and execution-context location metadata for Spring AOP.

Parent context: [../AGENTS.md](../AGENTS.md). Owning module: [dragon-rider-rune-ward](../../../../../../AGENTS.md). Project overview: [architecture/build guide](../../../../../../../AGENTS.md).

This is a leaf directory; there are no child directories in the inspected snapshot.

## Direct files

| File | Responsibility and useful details |
| --- | --- |
| [ContextLocation.java](ContextLocation.java) | Locations from which feature advice obtains execution-context data. |
| [FeatureAdvisor.java](FeatureAdvisor.java) | Spring AOP advice that evaluates feature annotations and chooses the delegated method/bean. Methods: `invoke`, `check`, `invokeAlterBean`, `invokeAlterClazz`. 10 distinct public/protected method names in total. Empty or null-only bodies include `if`; inspect whether they are intentional no-ops or unfinished operations. |
| [FeatureAutoProxy.java](FeatureAutoProxy.java) | Creates Spring proxies for feature-aware beans. Methods: `getAdvicesAndAdvisorsForBean`. Empty or null-only bodies include `if`; inspect whether they are intentional no-ops or unfinished operations. |
| [Flip.java](Flip.java) | Feature-switch annotation consumed by the AOP integration. |
| [package-info.java](package-info.java) | Package declaration/documentation; no executable class is declared. |

## Change guidance

- Follow the existing module extension contracts and reuse its helpers/configuration. Related project types imported here are linked below.

## Related project types imported here

| Type | Local consumers |
| --- | --- |
| [DragonRider](../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/DragonRider.java) | `FeatureAdvisor` |
| [ToggleContext](../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/core/ToggleContext.java) | `FeatureAdvisor` |
| [ToggleDoctrine](../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/core/ToggleDoctrine.java) | `FeatureAdvisor` |
| [Util](../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/utils/Util.java) | `FeatureAdvisor` |

## Related test entry points

- [dragon-rider/dragon-rider-rune-ward/src/test/java/org/dragonrider/runeward/FeatureAdvisorBisTest.java](../../../../../test/java/org/dragonrider/runeward/FeatureAdvisorBisTest.java).
- [dragon-rider/dragon-rider-rune-ward/src/test/java/org/dragonrider/runeward/FeatureAdvisorTest.java](../../../../../test/java/org/dragonrider/runeward/FeatureAdvisorTest.java).
- [dragon-rider/dragon-rider-rune-ward/src/test/java/org/dragonrider/runeward/cglib/FeatureAdvisorCGLIBTest.java](../../../../../test/java/org/dragonrider/runeward/cglib/FeatureAdvisorCGLIBTest.java).
- [dragon-rider/dragon-rider-rune-ward/src/test/java/org/dragonrider/runeward/test/service/FlippingRepositoryEnglish.java](../../../../../test/java/org/dragonrider/runeward/test/service/FlippingRepositoryEnglish.java).
- [dragon-rider/dragon-rider-rune-ward/src/test/java/org/dragonrider/runeward/test/service/FlippingRepositoryFrench.java](../../../../../test/java/org/dragonrider/runeward/test/service/FlippingRepositoryFrench.java).
- [dragon-rider/dragon-rider-rune-ward/src/test/java/org/dragonrider/runeward/test/service/FlippingRepositoryStereotype.java](../../../../../test/java/org/dragonrider/runeward/test/service/FlippingRepositoryStereotype.java).
- [dragon-rider/dragon-rider-rune-ward/src/test/java/org/dragonrider/runeward/test/service/FlippingRepositoryTest.java](../../../../../test/java/org/dragonrider/runeward/test/service/FlippingRepositoryTest.java).
- [dragon-rider/dragon-rider-rune-ward/src/test/java/org/dragonrider/runeward/test/service/FlippingServiceEnglish.java](../../../../../test/java/org/dragonrider/runeward/test/service/FlippingServiceEnglish.java).

Further tests reference these types; search the source names and inspect inherited contract suites for complete coverage.
