<!-- Hierarchical repository guide. Keep paths and responsibilities aligned with the source. -->
# Agent guide: dragon-rider/dragon-rider-test/src/main/java/org/dragonrider/test/cache

Reusable JUnit cache-manager contract suite.

Parent context: [../AGENTS.md](../AGENTS.md). Owning module: [dragon-rider-test](../../../../../../../AGENTS.md). Project overview: [architecture/build guide](../../../../../../../../AGENTS.md).

This is a leaf directory; there are no child directories in the inspected snapshot.

## Direct files

| File | Responsibility and useful details |
| --- | --- |
| [AbstractCacheManagerJUnitTest.java](AbstractCacheManagerJUnitTest.java) | Published reusable JUnit contract suite. Declaration: `public abstract class AbstractCacheManagerJUnitTest`. Methods: `initialize`, `clean`, `testPutOK`, `testPutSeveral`, `testPutAvoidDoublon`, `testEvictOK`, `testEvictFeatureNotExist`, `testClear`. 9 distinct public/protected method names in total. |
| [package-info.java](package-info.java) | Package declaration/documentation; no executable class is declared. |

## Change guidance

- Follow the existing module extension contracts and reuse its helpers/configuration. Related project types imported here are linked below.

## Related project types imported here

| Type | Local consumers |
| --- | --- |
| [DRAGONRIDERCacheManager](../../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/cache/DRAGONRIDERCacheManager.java) | `AbstractCacheManagerJUnitTest` |
| [Feature](../../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/core/Feature.java) | `AbstractCacheManagerJUnitTest` |
