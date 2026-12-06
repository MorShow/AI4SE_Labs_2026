<!-- Hierarchical repository guide. Keep paths and responsibilities aligned with the source. -->
# Agent guide: dragon-rider/dragon-rider-rune-ward/src/test/java/org/dragonrider/runeward/test/context

Test package for execution-context propagation into feature-based delegation in dragon-rider-rune-ward.

Parent context: [../AGENTS.md](../AGENTS.md). Owning module: [dragon-rider-rune-ward](../../../../../../../../AGENTS.md). Project overview: [architecture/build guide](../../../../../../../../../AGENTS.md).

This is a leaf directory; there are no child directories in the inspected snapshot.

## Direct files

| File | Responsibility and useful details |
| --- | --- |
| [ContextService.java](ContextService.java) | Test fixture, example, or helper used by this module tests. Declaration: `public interface ContextService`. |
| [ContextServiceEnglishImpl.java](ContextServiceEnglishImpl.java) | Test fixture, example, or helper used by this module tests. Declaration: `public class ContextServiceEnglishImpl implements ContextService`. Methods: `sayHelloWithThreadLocal`, `sayHelloWithParameter`. |
| [ContextServiceFrenchImpl.java](ContextServiceFrenchImpl.java) | Test fixture, example, or helper used by this module tests. Declaration: `public class ContextServiceFrenchImpl implements ContextService`. Methods: `sayHelloWithThreadLocal`, `sayHelloWithParameter`. |
| [ContextStrategy.java](ContextStrategy.java) | Test fixture, example, or helper used by this module tests. Declaration: `public class ContextStrategy extends RevolvingDoctrine`. Methods: `evaluate`. |
| [package-info.java](package-info.java) | Package declaration/documentation; no executable class is declared. Source includes TODO/FIXME notes. |

## Change guidance

- Reuse the module test setup and shared contract superclasses; inspect inherited tests as well as local @Test methods.
- Keep referenced XML, SQL, properties, or backend fixtures aligned with test initialization. Integration naming and lifecycle are described in the module/project guides.

## Related project types imported here

| Type | Local consumers |
| --- | --- |
| [RelicVault](../../../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/core/RelicVault.java) | `ContextStrategy` |
| [ToggleContext](../../../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/core/ToggleContext.java) | `ContextService`, `ContextServiceEnglishImpl`, `ContextServiceFrenchImpl`, `ContextStrategy` |
| [RevolvingDoctrine](../../../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/strategy/RevolvingDoctrine.java) | `ContextStrategy` |
| [ContextLocation](../../../../../../../main/java/org/dragonrider/runeward/ContextLocation.java) | `ContextService` |
| [Flip](../../../../../../../main/java/org/dragonrider/runeward/Flip.java) | `ContextService` |
