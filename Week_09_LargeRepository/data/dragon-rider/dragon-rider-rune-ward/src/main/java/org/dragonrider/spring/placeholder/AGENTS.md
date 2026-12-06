<!-- Hierarchical repository guide. Keep paths and responsibilities aligned with the source. -->
# Agent guide: dragon-rider/dragon-rider-rune-ward/src/main/java/org/dragonrider/spring/placeholder

Resolve Spring bean-definition placeholders from DragonRider properties.

Parent context: [../AGENTS.md](../AGENTS.md). Owning module: [dragon-rider-rune-ward](../../../../../../../AGENTS.md). Project overview: [architecture/build guide](../../../../../../../../AGENTS.md).

This is a leaf directory; there are no child directories in the inspected snapshot.

## Direct files

| File | Responsibility and useful details |
| --- | --- |
| [DragonRiderPropertiesPlaceHolderConfigurer.java](DragonRiderPropertiesPlaceHolderConfigurer.java) | Spring BeanFactory post-processor resolving bean-definition placeholders from the property store. Methods: `postProcessBeanFactory`. 11 distinct public/protected method names in total. |
| [package-info.java](package-info.java) | Package declaration/documentation; no executable class is declared. |
| [PropertiesPlaceHolderBeanDefinitionVisitor.java](PropertiesPlaceHolderBeanDefinitionVisitor.java) | Visits Spring bean definitions to replace property placeholder values. Methods: `resolveStringValue`, `parseStringValue`. |

## Change guidance

- Follow the existing module extension contracts and reuse its helpers/configuration. Related project types imported here are linked below.

## Related project types imported here

| Type | Local consumers |
| --- | --- |
| [DragonRider](../../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/DragonRider.java) | `DragonRiderPropertiesPlaceHolderConfigurer`, `PropertiesPlaceHolderBeanDefinitionVisitor` |
| [Feature](../../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/core/Feature.java) | `PropertiesPlaceHolderBeanDefinitionVisitor` |
| [FeatureNotFoundException](../../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/exception/FeatureNotFoundException.java) | `PropertiesPlaceHolderBeanDefinitionVisitor` |
| [PropertyNotFoundException](../../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/exception/PropertyNotFoundException.java) | `PropertiesPlaceHolderBeanDefinitionVisitor` |
| [Property](../../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/property/Property.java) | `PropertiesPlaceHolderBeanDefinitionVisitor` |
