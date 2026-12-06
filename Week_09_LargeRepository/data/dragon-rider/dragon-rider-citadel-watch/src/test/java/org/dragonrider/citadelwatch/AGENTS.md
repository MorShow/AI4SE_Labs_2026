<!-- Hierarchical repository guide. Keep paths and responsibilities aligned with the source. -->
# Agent guide: dragon-rider/dragon-rider-citadel-watch/src/test/java/org/dragonrider/citadelwatch

Test package and support fixtures for jMX management integration: Spring-exported MBeans expose feature operations; the remote client classes are placeholders.

Parent context: [../AGENTS.md](../AGENTS.md). Owning module: [dragon-rider-citadel-watch](../../../../../../AGENTS.md). Project overview: [architecture/build guide](../../../../../../../AGENTS.md).

## Immediate subdirectories

| Child guide | Responsibility | Original files below |
| --- | --- | ---: |
| [client/](client/AGENTS.md) | Test package and support fixtures for jMX management integration: Spring-exported MBeans expose feature operations; the remote client classes are placeholders. | 3 |

## Direct files

| File | Responsibility and useful details |
| --- | --- |
| [DRAGONRIDERMBeanTest.java](DRAGONRIDERMBeanTest.java) | JUnit test class with 6 local @Test methods. Declaration: `public class DRAGONRIDERMBeanTest`. Methods: `tearDown`, `should_retrieve_features_status`, `should_retrieve_changed_features_status`, `should_enable_feature`, `should_disable_feature`, `should_get_feature_auth_roles`, `defaultInitialisation`, `should_add_auth_role_to_feature`, `should_remove_auth_role_from_feature`. 10 distinct public/protected method names in total. |
| [SampleCITADELWATCH.java](SampleCITADELWATCH.java) | Test fixture, example, or helper used by this module tests. Declaration: `public class SampleCITADELWATCH`. Methods: `main`. Empty or null-only bodies include `main`; inspect whether they are intentional no-ops or unfinished operations. |

## Change guidance

- Reuse the module test setup and shared contract superclasses; inspect inherited tests as well as local @Test methods.
- Keep referenced XML, SQL, properties, or backend fixtures aligned with test initialization. Integration naming and lifecycle are described in the module/project guides.

## Related project types imported here

| Type | Local consumers |
| --- | --- |
| [DragonRider](../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/DragonRider.java) | `DRAGONRIDERMBeanTest` |
| [AssertDragonRider](../../../../../../../dragon-rider-test/src/main/java/org/dragonrider/test/AssertDragonRider.java) | `DRAGONRIDERMBeanTest` |
