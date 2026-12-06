<!-- Hierarchical repository guide. Keep paths and responsibilities aligned with the source. -->
# Agent guide: dragon-rider/dragon-rider-core/src/main/java/org/dragonrider/conf

XML configuration parsing/export, parsed feature/property containers, and parser error handling.

Parent context: [../AGENTS.md](../AGENTS.md). Owning module: [dragon-rider-core](../../../../../../AGENTS.md). Project overview: [architecture/build guide](../../../../../../../AGENTS.md).

This is a leaf directory; there are no child directories in the inspected snapshot.

## Direct files

| File | Responsibility and useful details |
| --- | --- |
| [package-info.java](package-info.java) | Package declaration/documentation; no executable class is declared. |
| [XmlConfig.java](XmlConfig.java) | Parsed XML container holding feature and property definitions. Methods: `getFeatures`, `setFeatures`, `getProperties`, `setProperties`. |
| [XmlParser.java](XmlParser.java) | Loads/validates feature/property XML and exports configured values back to XML. Methods: `parseConfigurationFile`, `parseFeaturesTag`, `exportFeatures`, `exportProperties`, `exportAll`, `escapeXML`. 7 distinct public/protected method names in total. Empty or null-only bodies include `if`; inspect whether they are intentional no-ops or unfinished operations. |
| [XmlParserErrorHandler.java](XmlParserErrorHandler.java) | XML parser warning/error/fatal-error handling. Methods: `warning`, `fatalError`, `error`. Empty or null-only bodies include `warning`; inspect whether they are intentional no-ops or unfinished operations. |

## Change guidance

- Follow the existing module extension contracts and reuse its helpers/configuration. Related project types imported here are linked below.

## Related project types imported here

| Type | Local consumers |
| --- | --- |
| [Feature](../core/Feature.java) | `XmlConfig`, `XmlParser` |
| [ToggleDoctrine](../core/ToggleDoctrine.java) | `XmlParser` |
| [EstateScroll](../property/EstateScroll.java) | `XmlParser` |
| [Property](../property/Property.java) | `XmlConfig`, `XmlParser` |
| [MappingUtil](../utils/MappingUtil.java) | `XmlParser` |

## Related test entry points

- [dragon-rider/dragon-rider-core/src/test/java/org/dragonrider/test/parser/FeatureXmlParserTest.java](../../../../../test/java/org/dragonrider/test/parser/FeatureXmlParserTest.java).
- [dragon-rider/dragon-rider-core/src/test/java/org/dragonrider/test/parser/XmlParserTest.java](../../../../../test/java/org/dragonrider/test/parser/XmlParserTest.java).
