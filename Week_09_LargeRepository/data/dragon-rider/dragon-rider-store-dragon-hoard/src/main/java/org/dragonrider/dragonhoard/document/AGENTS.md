<!-- Hierarchical repository guide. Keep paths and responsibilities aligned with the source. -->
# Agent guide: dragon-rider/dragon-rider-store-dragon-hoard/src/main/java/org/dragonrider/dragonhoard/document

Document models for persisted features, properties, and audit events, with Lombok-generated accessors.

Parent context: [../AGENTS.md](../AGENTS.md). Owning module: [dragon-rider-store-dragon-hoard](../../../../../../../AGENTS.md). Project overview: [architecture/build guide](../../../../../../../../AGENTS.md).

This is a leaf directory; there are no child directories in the inspected snapshot.

## Direct files

| File | Responsibility and useful details |
| --- | --- |
| [DragonHoardEvent.java](DragonHoardEvent.java) | Persisted document model. Declaration: `public class DragonHoardEvent extends DragonHoardDocument`. Methods: `getType`, `setType`, `getEvent`, `setEvent`. |
| [DragonHoardFeature.java](DragonHoardFeature.java) | Persisted document model. Declaration: `public class DragonHoardFeature extends DragonHoardDocument`. Methods: `getType`, `setType`, `getFeature`, `setFeature`. |
| [DragonHoardProperty.java](DragonHoardProperty.java) | Persisted document model. Declaration: `public class DragonHoardProperty extends DragonHoardDocument`. Methods: `getType`, `setType`, `getProperty`, `setProperty`. |

## Change guidance

- Follow the existing module extension contracts and reuse its helpers/configuration. Related project types imported here are linked below.
