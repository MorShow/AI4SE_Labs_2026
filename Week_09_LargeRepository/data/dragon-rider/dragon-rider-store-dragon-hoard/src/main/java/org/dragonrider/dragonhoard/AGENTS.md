<!-- Hierarchical repository guide. Keep paths and responsibilities aligned with the source. -->
# Agent guide: dragon-rider/dragon-rider-store-dragon-hoard/src/main/java/org/dragonrider/dragonhoard

Backend connection, constants, mapping, or integration types. CouchDB-style document persistence using Ektorp/LightCouch dependencies, document models, views, and feature/property/event stores.

Parent context: [../AGENTS.md](../AGENTS.md). Owning module: [dragon-rider-store-dragon-hoard](../../../../../../AGENTS.md). Project overview: [architecture/build guide](../../../../../../../AGENTS.md).

## Immediate subdirectories

| Child guide | Responsibility | Original files below |
| --- | --- | ---: |
| [document/](document/AGENTS.md) | Document models for persisted features, properties, and audit events, with Lombok-generated accessors. | 3 |
| [store/](store/AGENTS.md) | Persistence adapter implementations for this module. CouchDB-style document persistence using Ektorp/LightCouch dependencies, document models, views, and feature/property/event stores. | 3 |

## Direct files

| File | Responsibility and useful details |
| --- | --- |
| [DragonHoardConnection.java](DragonHoardConnection.java) | Backend connection/client configuration and lifecycle support. Methods: `featureType`, `propertyType`, `eventType`, `url`, `dbName`, `host`, `port`, `userName`, `password`, `enableSsl`. 24 distinct public/protected method names in total. |
| [DragonHoardConstants.java](DragonHoardConstants.java) | Shared names, keys, schema fields, or configuration constants for this integration. |
| [DragonHoardEventView.java](DragonHoardEventView.java) | Backend document view/repository support. Declaration: `public class DragonHoardEventView extends DragonHoardRepositorySupport<DragonHoardEvent>`. |
| [DragonHoardFeatureView.java](DragonHoardFeatureView.java) | Backend document view/repository support. Declaration: `public class DragonHoardFeatureView extends DragonHoardRepositorySupport<DragonHoardFeature>`. |
| [DragonHoardPropertyView.java](DragonHoardPropertyView.java) | Backend document view/repository support. Declaration: `public class DragonHoardPropertyView extends DragonHoardRepositorySupport<DragonHoardProperty>`. |

## Change guidance

- Follow the existing module extension contracts and reuse its helpers/configuration. Related project types imported here are linked below.

## Related project types imported here

| Type | Local consumers |
| --- | --- |
| [DragonHoardEvent](document/DragonHoardEvent.java) | `DragonHoardEventView` |
| [DragonHoardFeature](document/DragonHoardFeature.java) | `DragonHoardFeatureView` |
| [DragonHoardProperty](document/DragonHoardProperty.java) | `DragonHoardPropertyView` |
