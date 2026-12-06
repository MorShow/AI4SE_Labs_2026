<!-- Hierarchical repository guide. Keep paths and responsibilities aligned with the source. -->
# Agent guide: dragon-rider/dragon-rider-rune-ward/src/main/java/org/dragonrider/spring/autowire

Feature/property injection annotations and the Spring BeanPostProcessor that resolves them.

Parent context: [../AGENTS.md](../AGENTS.md). Owning module: [dragon-rider-rune-ward](../../../../../../../AGENTS.md). Project overview: [architecture/build guide](../../../../../../../../AGENTS.md).

This is a leaf directory; there are no child directories in the inspected snapshot.

## Direct files

| File | Responsibility and useful details |
| --- | --- |
| [AutowiredDRAGONRIDERBeanPostProcessor.java](AutowiredDRAGONRIDERBeanPostProcessor.java) | Processes feature/property injection annotations on Spring-managed beans. Methods: `postProcessBeforeInitialization`, `postProcessAfterInitialization`. |
| [DRAGONRIDERFeature.java](DRAGONRIDERFeature.java) | Annotation identifying a feature value to inject into a Spring bean. |
| [DRAGONRIDERProperty.java](DRAGONRIDERProperty.java) | Annotation identifying a runtime property value to inject into a Spring bean. |
| [package-info.java](package-info.java) | Package declaration/documentation; no executable class is declared. |

## Change guidance

- Follow the existing module extension contracts and reuse its helpers/configuration. Related project types imported here are linked below.

## Related project types imported here

| Type | Local consumers |
| --- | --- |
| [DragonRider](../../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/DragonRider.java) | `AutowiredDRAGONRIDERBeanPostProcessor` |
| [Feature](../../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/core/Feature.java) | `AutowiredDRAGONRIDERBeanPostProcessor` |
| [Property](../../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/property/Property.java) | `AutowiredDRAGONRIDERBeanPostProcessor` |
