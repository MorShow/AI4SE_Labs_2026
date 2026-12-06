<!-- Hierarchical repository guide. Keep paths and responsibilities aligned with the source. -->
# Agent guide: dragon-rider/dragon-rider-rune-ward/src/test/java/org/dragonrider/runeward/tag

Test package for Spring feature/property annotation injection in dragon-rider-rune-ward.

Parent context: [../AGENTS.md](../AGENTS.md). Owning module: [dragon-rider-rune-ward](../../../../../../../AGENTS.md). Project overview: [architecture/build guide](../../../../../../../../AGENTS.md).

This is a leaf directory; there are no child directories in the inspected snapshot.

## Direct files

| File | Responsibility and useful details |
| --- | --- |
| [DRAGONRIDERBeanPostProcessorTest.java](DRAGONRIDERBeanPostProcessorTest.java) | JUnit test class with 5 local @Test methods. Declaration: `public class DRAGONRIDERBeanPostProcessorTest`. Methods: `testPostProcessorNullBean`, `testDRAGONRIDERTagOK`, `testDRAGONRIDERTagEmpty`, `testDRAGONRIDERTagAuthorisationManager`, `contextLocationparsing`. |
| [package-info.java](package-info.java) | Package declaration/documentation; no executable class is declared. Source includes TODO/FIXME notes. |

## Change guidance

- Reuse the module test setup and shared contract superclasses; inspect inherited tests as well as local @Test methods.
- Keep referenced XML, SQL, properties, or backend fixtures aligned with test initialization. Integration naming and lifecycle are described in the module/project guides.

## Related project types imported here

| Type | Local consumers |
| --- | --- |
| [ContextLocation](../../../../../../main/java/org/dragonrider/runeward/ContextLocation.java) | `DRAGONRIDERBeanPostProcessorTest` |
| [AutowiredDRAGONRIDERBeanPostProcessor](../../../../../../main/java/org/dragonrider/spring/autowire/AutowiredDRAGONRIDERBeanPostProcessor.java) | `DRAGONRIDERBeanPostProcessorTest` |
