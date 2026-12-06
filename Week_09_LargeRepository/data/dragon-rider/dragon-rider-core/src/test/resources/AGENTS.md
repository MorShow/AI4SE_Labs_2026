<!-- Hierarchical repository guide. Keep paths and responsibilities aligned with the source. -->
# Agent guide: dragon-rider/dragon-rider-core/src/test/resources

Test classpath fixtures for dragon-rider-core: configuration, datasets, and any local backend/schema setup used by its Java tests.

Parent context: [../AGENTS.md](../AGENTS.md). Owning module: [dragon-rider-core](../../../AGENTS.md). Project overview: [architecture/build guide](../../../../AGENTS.md).

This is a leaf directory; there are no child directories in the inspected snapshot.

## Direct files

| File | Responsibility and useful details |
| --- | --- |
| [applicationContext.xml](applicationContext.xml) | Spring bean-wiring fixture: `dragon-rider.store`, `dragon-rider.cache`, `dragon-rider.storeproxy`, `dragon-rider`, `org.dragon-rider.security.SpringSecurityAuthorisationManager`. |
| [ddl-prefix-data.sql](ddl-prefix-data.sql) | SQL test dataset/schema fixture. Exercises configurable table prefixes. |
| [ddl-prefix-schema.sql](ddl-prefix-schema.sql) | SQL test dataset/schema fixture. Declared tables: `T_DRAGONRIDER_FEATURES_01`, `T_DRAGONRIDER_ROLES_01`, `T_DRAGONRIDER_CUSTOM_PROPERTIES_01`, `T_DRAGONRIDER_PROPERTIES_01`, `T_DRAGONRIDER_AUDIT_01`. Exercises configurable table prefixes. |
| [dragon-rider-parser-all.xml](dragon-rider-parser-all.xml) | Feature/property XML configuration fixture; 5 feature elements and 15 property elements. |
| [dragon-rider-parser-features.xml](dragon-rider-parser-features.xml) | XML test/configuration fixture with root element `features`. |
| [dragon-rider-parser-properties.xml](dragon-rider-parser-properties.xml) | Feature/property XML configuration fixture; 0 feature elements and 7 property elements. |
| [dragon-rider.xml](dragon-rider.xml) | Feature/property XML configuration fixture; 5 feature elements and 15 property elements. |
| [ff-invalidstore.sql](ff-invalidstore.sql) | SQL test dataset/schema fixture. |
| [ff-store.sql](ff-store.sql) | SQL test dataset/schema fixture. |
| [logback.xml](logback.xml) | Logging configuration for test execution. |
| [named-schema-ddl.sql](named-schema-ddl.sql) | SQL test dataset/schema fixture. Declared tables: `DRAGONRIDER.DRAGONRIDER_FEATURES`, `DRAGONRIDER.DRAGONRIDER_ROLES`, `DRAGONRIDER.DRAGONRIDER_CUSTOM_PROPERTIES`, `DRAGONRIDER.DRAGONRIDER_PROPERTIES`, `DRAGONRIDER.DRAGONRIDER_AUDIT`. Check schema/table names against the associated query builder. |
| [schemanamed-ff-store.sql](schemanamed-ff-store.sql) | SQL test dataset/schema fixture. Check schema/table names against the associated query builder. |
| [test-clientFilterStrategy.xml](test-clientFilterStrategy.xml) | XML test/configuration fixture with root element `features`. |
| [test-expressionFlipStategy-ok.xml](test-expressionFlipStategy-ok.xml) | XML test/configuration fixture with root element `features`. |
| [test-feature-ko1.xml](test-feature-ko1.xml) | Feature/property XML configuration fixture; 1 feature elements and 0 property elements. |
| [test-feature-ko2.xml](test-feature-ko2.xml) | Feature/property XML configuration fixture; 1 feature elements and 0 property elements. |
| [test-feature-ko3.xml](test-feature-ko3.xml) | XML test/configuration fixture with root element `features`. |
| [test-feature-ko4.xml](test-feature-ko4.xml) | Feature/property XML configuration fixture; 1 feature elements and 0 property elements. |
| [test-feature-ko5.xml](test-feature-ko5.xml) | Feature/property XML configuration fixture; 2 feature elements and 0 property elements. |
| [test-feature-ko6.xml](test-feature-ko6.xml) | Feature/property XML configuration fixture; 2 feature elements and 0 property elements. |
| [test-feature-ko7.xml](test-feature-ko7.xml) | Feature/property XML configuration fixture; 1 feature elements and 0 property elements. |
| [test-featureXmlParserTest-import-export.xml](test-featureXmlParserTest-import-export.xml) | XML test/configuration fixture with root element `features`. |
| [test-featureXmlParserTest-ko-enablerequired.xml](test-featureXmlParserTest-ko-enablerequired.xml) | Feature/property XML configuration fixture; 1 feature elements and 0 property elements. |
| [test-featureXmlParserTest-ko-uidrequired.xml](test-featureXmlParserTest-ko-uidrequired.xml) | Feature/property XML configuration fixture; 1 feature elements and 0 property elements. |
| [test-featureXmlParserTest-ok.xml](test-featureXmlParserTest-ok.xml) | XML test/configuration fixture with root element `features`. |
| [test-ponderationStrategy-ko.xml](test-ponderationStrategy-ko.xml) | Feature/property XML configuration fixture; 4 feature elements and 0 property elements. |
| [test-ponderationStrategy-ok.xml](test-ponderationStrategy-ok.xml) | XML test/configuration fixture with root element `features`. |
| [test-property1.xml](test-property1.xml) | Feature/property XML configuration fixture; 0 feature elements and 1 property elements. |
| [test-property2.xml](test-property2.xml) | Feature/property XML configuration fixture; 0 feature elements and 1 property elements. |
| [test-property3.xml](test-property3.xml) | Feature/property XML configuration fixture; 0 feature elements and 1 property elements. |
| [test-property4.xml](test-property4.xml) | Feature/property XML configuration fixture; 0 feature elements and 1 property elements. |
| [test-property5.xml](test-property5.xml) | Feature/property XML configuration fixture; 0 feature elements and 2 property elements. |
| [test-releaseDateStrategyTest-ok.xml](test-releaseDateStrategyTest-ok.xml) | XML test/configuration fixture with root element `features`. |
| [test-serverFilterStrategy.xml](test-serverFilterStrategy.xml) | XML test/configuration fixture with root element `features`. |
| [test-strategy-officehour.xml](test-strategy-officehour.xml) | XML test/configuration fixture with root element `features`. |

## Change guidance

- Reuse the module test setup and shared contract superclasses; inspect inherited tests as well as local @Test methods.
- Keep referenced XML, SQL, properties, or backend fixtures aligned with test initialization. Integration naming and lifecycle are described in the module/project guides.
