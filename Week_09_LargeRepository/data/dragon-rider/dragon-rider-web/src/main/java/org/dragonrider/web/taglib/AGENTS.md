<!-- Hierarchical repository guide. Keep paths and responsibilities aligned with the source. -->
# Agent guide: dragon-rider/dragon-rider-web/src/main/java/org/dragonrider/web/taglib

JSP enable/disable feature tags and common feature lookup, scope, and lifecycle handling.

Parent context: [../AGENTS.md](../AGENTS.md). Owning module: [dragon-rider-web](../../../../../../../AGENTS.md). Project overview: [architecture/build guide](../../../../../../../../AGENTS.md).

This is a leaf directory; there are no child directories in the inspected snapshot.

## Direct files

| File | Responsibility and useful details |
| --- | --- |
| [AbstractFeatureTag.java](AbstractFeatureTag.java) | JSP tag base for feature lookup, evaluation variables/scopes, and tag lifecycle. Methods: `displayError`, `doStartTag`, `eval`, `evalWithExecutionContext`, `release`. 14 distinct public/protected method names in total. |
| [FeatureTagDisable.java](FeatureTagDisable.java) | JSP conditional tag displaying content when the feature evaluates disabled. Methods: `evalWithExecutionContext`. |
| [FeatureTagEnable.java](FeatureTagEnable.java) | JSP conditional tag displaying content when the feature evaluates enabled. Methods: `evalWithExecutionContext`. |
| [package-info.java](package-info.java) | Package declaration/documentation; no executable class is declared. |

## Change guidance

- Follow the existing module extension contracts and reuse its helpers/configuration. Related project types imported here are linked below.

## Related project types imported here

| Type | Local consumers |
| --- | --- |
| [DragonRider](../../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/DragonRider.java) | `AbstractFeatureTag`, `FeatureTagDisable`, `FeatureTagEnable` |
| [Feature](../../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/core/Feature.java) | `FeatureTagEnable` |
| [RelicVault](../../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/core/RelicVault.java) | `FeatureTagEnable` |
| [ToggleContext](../../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/core/ToggleContext.java) | `AbstractFeatureTag`, `FeatureTagDisable`, `FeatureTagEnable` |

## Related test entry points

- [dragon-rider/dragon-rider-web/src/test/java/org/dragonrider/web/taglib/FeatureTagEnableTest.java](../../../../../../test/java/org/dragonrider/web/taglib/FeatureTagEnableTest.java).
