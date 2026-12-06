<!-- Hierarchical repository guide. Keep paths and responsibilities aligned with the source. -->
# Agent guide: dragon-rider/dragon-rider-core/src/test/java/org/dragonrider/test/parser

Test package for XML configuration validation, feature/property loading, parameters, and import/export in dragon-rider-core.

Parent context: [../AGENTS.md](../AGENTS.md). Owning module: [dragon-rider-core](../../../../../../../AGENTS.md). Project overview: [architecture/build guide](../../../../../../../../AGENTS.md).

This is a leaf directory; there are no child directories in the inspected snapshot.

## Direct files

| File | Responsibility and useful details |
| --- | --- |
| [FeatureXmlParserTest.java](FeatureXmlParserTest.java) | JUnit test class with 15 local @Test methods. Declaration: `public class FeatureXmlParserTest`. Methods: `testLoaderXMLFile`, `testSaxException`, `testNullFile`, `testLoaderRequiredUid`, `testLoaderRequiredEnable`, `testLoaderLoadInvalidStream`, `importThenExport`, `importThenExportFeatures2`, `importThenExportALL`, `testPropertiesParsing`. 15 distinct public/protected method names in total. |
| [ParameterUtilsTest.java](ParameterUtilsTest.java) | JUnit test class with 1 local @Test method. Declaration: `public class ParameterUtilsTest`. Methods: `testConstructorParameterUtils`. |
| [XmlParserTest.java](XmlParserTest.java) | JUnit test class with 13 local @Test methods. Declaration: `public class XmlParserTest`. Methods: `testParsingProperties`, `testParsingProperties2NoName`, `testParsingProperties3NoValue`, `testParsingPropertiesInvalidType`, `testParsingPropertiesMoreTag`, `testParsingFeatureNoClass`, `testParsingFeatureNoValue`, `testParsingFeatureInvalidTag`, `testParsingFeatureInvalidTag2`, `testParsingFeatureInvalidTag3`. 13 distinct public/protected method names in total. |

## Change guidance

- Reuse the module test setup and shared contract superclasses; inspect inherited tests as well as local @Test methods.
- Keep referenced XML, SQL, properties, or backend fixtures aligned with test initialization. Integration naming and lifecycle are described in the module/project guides.

## Related project types imported here

| Type | Local consumers |
| --- | --- |
| [XmlConfig](../../../../../../main/java/org/dragonrider/conf/XmlConfig.java) | `FeatureXmlParserTest` |
| [XmlParser](../../../../../../main/java/org/dragonrider/conf/XmlParser.java) | `FeatureXmlParserTest`, `XmlParserTest` |
| [XmlParserErrorHandler](../../../../../../main/java/org/dragonrider/conf/XmlParserErrorHandler.java) | `FeatureXmlParserTest` |
| [Feature](../../../../../../main/java/org/dragonrider/core/Feature.java) | `FeatureXmlParserTest` |
| [Property](../../../../../../main/java/org/dragonrider/property/Property.java) | `FeatureXmlParserTest`, `XmlParserTest` |
| [PropertyLogLevel](../../../../../../main/java/org/dragonrider/property/PropertyLogLevel.java) | `FeatureXmlParserTest` |
| [MappingUtil](../../../../../../main/java/org/dragonrider/utils/MappingUtil.java) | `ParameterUtilsTest` |
