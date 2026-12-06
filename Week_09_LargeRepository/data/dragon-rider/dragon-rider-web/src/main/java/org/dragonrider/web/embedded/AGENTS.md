<!-- Hierarchical repository guide. Keep paths and responsibilities aligned with the source. -->
# Agent guide: dragon-rider/dragon-rider-web/src/main/java/org/dragonrider/web/embedded

Older embedded console: HeraldServlet request handling, ConsoleOperations mutations, and ConsoleRenderer HTML rendering.

Parent context: [../AGENTS.md](../AGENTS.md). Owning module: [dragon-rider-web](../../../../../../../AGENTS.md). Project overview: [architecture/build guide](../../../../../../../../AGENTS.md).

This is a leaf directory; there are no child directories in the inspected snapshot.

## Direct files

| File | Responsibility and useful details |
| --- | --- |
| [ConsoleConstants.java](ConsoleConstants.java) | Shared names, keys, schema fields, or configuration constants for this integration. |
| [ConsoleOperations.java](ConsoleOperations.java) | Shared embedded-console feature/property mutation and import/export helpers. Methods: `createFeature`, `updateProperty`, `createProperty`, `updateFeatureDescription`, `importFile`, `exportFile`. |
| [ConsoleRenderer.java](ConsoleRenderer.java) | Builds embedded-console HTML using resource templates, messages, and feature/property information. Methods: `renderPage`, `renderPageMonitoring`, `msg`, `renderMsgProperty`, `renderMsgGroup`, `renderResources`, `renderMessageBox`, `renderValue`. |
| [HeraldServlet.java](HeraldServlet.java) | Older embedded console servlet handling initialization, rendering, form operations, and import/export. Methods: `init`, `doGet`, `pageMonitoring`, `pageCore`, `doPost`. 7 distinct public/protected method names in total. |
| [package-info.java](package-info.java) | Package declaration/documentation; no executable class is declared. |

## Change guidance

- Follow the existing module extension contracts and reuse its helpers/configuration. Related project types imported here are linked below.

## Related project types imported here

| Type | Local consumers |
| --- | --- |
| [DragonRider](../../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/DragonRider.java) | `ConsoleOperations`, `ConsoleRenderer`, `HeraldServlet` |
| [Event](../../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/audit/Event.java) | `ConsoleRenderer` |
| [EventQueryDefinition](../../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/audit/EventQueryDefinition.java) | `ConsoleRenderer` |
| [EventRepository](../../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/audit/repository/EventRepository.java) | `ConsoleRenderer` |
| [XmlConfig](../../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/conf/XmlConfig.java) | `ConsoleOperations` |
| [XmlParser](../../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/conf/XmlParser.java) | `ConsoleOperations` |
| [Feature](../../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/core/Feature.java) | `ConsoleOperations`, `ConsoleRenderer`, `HeraldServlet` |
| [RelicVault](../../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/core/RelicVault.java) | `ConsoleOperations` |
| [ToggleDoctrine](../../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/core/ToggleDoctrine.java) | `ConsoleOperations`, `ConsoleRenderer` |
| [EstateScroll](../../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/property/EstateScroll.java) | `ConsoleRenderer` |
| [Property](../../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/property/Property.java) | `ConsoleOperations`, `ConsoleRenderer`, `HeraldServlet` |
| [PropertyBigDecimal](../../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/property/PropertyBigDecimal.java) | `ConsoleRenderer` |
| [PropertyBigInteger](../../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/property/PropertyBigInteger.java) | `ConsoleRenderer` |
| [PropertyBoolean](../../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/property/PropertyBoolean.java) | `ConsoleRenderer` |
| [PropertyByte](../../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/property/PropertyByte.java) | `ConsoleRenderer` |
| [PropertyDouble](../../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/property/PropertyDouble.java) | `ConsoleRenderer` |
| [PropertyFloat](../../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/property/PropertyFloat.java) | `ConsoleRenderer` |
| [PropertyInt](../../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/property/PropertyInt.java) | `ConsoleRenderer` |

Additional local dependencies are visible in the Java import lists.
