<!-- Hierarchical repository guide. Keep paths and responsibilities aligned with the source. -->
# Agent guide: dragon-rider/dragon-rider-rune-ward/src/main/java/org/dragonrider/spring/namespace

Spring XML namespace handler, element constants, and bean/placeholder definition parsers.

Parent context: [../AGENTS.md](../AGENTS.md). Owning module: [dragon-rider-rune-ward](../../../../../../../AGENTS.md). Project overview: [architecture/build guide](../../../../../../../../AGENTS.md).

This is a leaf directory; there are no child directories in the inspected snapshot.

## Direct files

| File | Responsibility and useful details |
| --- | --- |
| [DragonRiderBeanDefinitionParser.java](DragonRiderBeanDefinitionParser.java) | Parses DragonRider Spring XML elements into bean definitions. Methods: `postProcess`. 2 distinct public/protected method names in total. |
| [DragonRiderNameSpaceConstants.java](DragonRiderNameSpaceConstants.java) | Shared names, keys, schema fields, or configuration constants for this integration. |
| [DragonRiderNameSpaceHandler.java](DragonRiderNameSpaceHandler.java) | Registers parsers for the custom Spring XML namespace. Methods: `init`. |
| [DRAGONRIDERPlaceHolderBeanDefinitionParser.java](DRAGONRIDERPlaceHolderBeanDefinitionParser.java) | Parses the custom Spring XML property-placeholder element. Methods: `parse`. |
| [package-info.java](package-info.java) | Package declaration/documentation; no executable class is declared. |

## Change guidance

- Follow the existing module extension contracts and reuse its helpers/configuration. Related project types imported here are linked below.

## Related project types imported here

| Type | Local consumers |
| --- | --- |
| [DragonRider](../../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/DragonRider.java) | `DragonRiderBeanDefinitionParser` |
| [InMemoryPropertyStore](../../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/property/store/InMemoryPropertyStore.java) | `DragonRiderBeanDefinitionParser` |
| [InMemoryRelicVault](../../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/store/InMemoryRelicVault.java) | `DragonRiderBeanDefinitionParser` |
| [DragonRiderPropertiesPlaceHolderConfigurer](../placeholder/DragonRiderPropertiesPlaceHolderConfigurer.java) | `DRAGONRIDERPlaceHolderBeanDefinitionParser` |
