<!-- Hierarchical repository guide. Keep paths and responsibilities aligned with the source. -->
# Agent guide: dragon-rider/dragon-rider-web/src/test/java/org/dragonrider/web/taglib

Test package for JSP feature-tag evaluation and rendering behavior in dragon-rider-web.

Parent context: [../AGENTS.md](../AGENTS.md). Owning module: [dragon-rider-web](../../../../../../../AGENTS.md). Project overview: [architecture/build guide](../../../../../../../../AGENTS.md).

This is a leaf directory; there are no child directories in the inspected snapshot.

## Direct files

| File | Responsibility and useful details |
| --- | --- |
| [FeatureTagEnableTest.java](FeatureTagEnableTest.java) | JUnit test class with 2 local @Test methods. Declaration: `public class FeatureTagEnableTest`. Methods: `it_should_render_feature_using_current_execution_context`, `it_should_render_feature_using_new_execution_context_because_of_http_session_sharing`. 3 distinct public/protected method names in total. |

## Change guidance

- Reuse the module test setup and shared contract superclasses; inspect inherited tests as well as local @Test methods.
- Keep referenced XML, SQL, properties, or backend fixtures aligned with test initialization. Integration naming and lifecycle are described in the module/project guides.

## Related project types imported here

| Type | Local consumers |
| --- | --- |
| [DragonRider](../../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/DragonRider.java) | `FeatureTagEnableTest` |
| [ToggleContext](../../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/core/ToggleContext.java) | `FeatureTagEnableTest` |
