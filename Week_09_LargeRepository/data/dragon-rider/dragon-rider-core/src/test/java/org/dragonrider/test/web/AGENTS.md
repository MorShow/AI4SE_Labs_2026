<!-- Hierarchical repository guide. Keep paths and responsibilities aligned with the source. -->
# Agent guide: dragon-rider/dragon-rider-core/src/test/java/org/dragonrider/test/web

Test package for web/API configuration in dragon-rider-core.

Parent context: [../AGENTS.md](../AGENTS.md). Owning module: [dragon-rider-core](../../../../../../../AGENTS.md). Project overview: [architecture/build guide](../../../../../../../../AGENTS.md).

This is a leaf directory; there are no child directories in the inspected snapshot.

## Direct files

| File | Responsibility and useful details |
| --- | --- |
| [ApiConfigTest.java](ApiConfigTest.java) | JUnit test class with 2 local @Test methods. Declaration: `public class ApiConfigTest`. Methods: `testApiConfig`, `tesApiConfigBuilder`. |
| [package-info.java](package-info.java) | Package declaration/documentation; no executable class is declared. Source includes TODO/FIXME notes. |

## Change guidance

- Reuse the module test setup and shared contract superclasses; inspect inherited tests as well as local @Test methods.
- Keep referenced XML, SQL, properties, or backend fixtures aligned with test initialization. Integration naming and lifecycle are described in the module/project guides.

## Related project types imported here

| Type | Local consumers |
| --- | --- |
| [DragonRider](../../../../../../main/java/org/dragonrider/DragonRider.java) | `ApiConfigTest` |
| [Util](../../../../../../main/java/org/dragonrider/utils/Util.java) | `ApiConfigTest` |
| [ApiConfig](../../../../../../main/java/org/dragonrider/web/ApiConfig.java) | `ApiConfigTest` |
| [ApiConfigBuilder](../../../../../../main/java/org/dragonrider/web/ApiConfigBuilder.java) | `ApiConfigTest` |
