<!-- Hierarchical repository guide. Keep paths and responsibilities aligned with the source. -->
# Agent guide: dragon-rider/dragon-rider-citadel-watch/src/main/java/org/dragonrider/citadelwatch

Spring-managed JMX feature operations and facade MBean; RelicVaultMBean is an empty placeholder.

Parent context: [../AGENTS.md](../AGENTS.md). Owning module: [dragon-rider-citadel-watch](../../../../../../AGENTS.md). Project overview: [architecture/build guide](../../../../../../../AGENTS.md).

## Immediate subdirectories

| Child guide | Responsibility | Original files below |
| --- | --- | ---: |
| [client/](client/AGENTS.md) | Three empty remote-client placeholder classes; there is no remote store behavior here yet. | 4 |

## Direct files

| File | Responsibility and useful details |
| --- | --- |
| [DRAGONRIDERMBean.java](DRAGONRIDERMBean.java) | Spring-managed facade MBean exposing feature status, state changes, and permissions. Methods: `enableFeature`, `disableFeature`, `grantRoleOnFeature`, `removeAuthRoleFromFeature`. 8 distinct public/protected method names in total. |
| [package-info.java](package-info.java) | Package declaration/documentation; no executable class is declared. |
| [RelicVaultMBean.java](RelicVaultMBean.java) | Empty class placeholder with no locally declared members. Declaration: `public class RelicVaultMBean`. |
| [RelicVaultMBeanSpring.java](RelicVaultMBeanSpring.java) | Spring-managed MBean delegating feature/group/store operations to a RelicVault. Methods: `enable`, `disable`, `exist`, `create`, `read`, `readAll`, `delete`, `update`, `grantRoleOnFeature`, `removeRoleFromFeature`. 20 distinct public/protected method names in total. Source includes TODO/FIXME notes. Empty or null-only bodies include `readAll`, `delete`, `update`, `grantRoleOnFeature`, `removeRoleFromFeature`, `enableGroup`; inspect whether they are intentional no-ops or unfinished operations. |

## Change guidance

- Follow the existing module extension contracts and reuse its helpers/configuration. Related project types imported here are linked below.

## Related project types imported here

| Type | Local consumers |
| --- | --- |
| [DragonRider](../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/DragonRider.java) | `DRAGONRIDERMBean` |
| [Feature](../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/core/Feature.java) | `DRAGONRIDERMBean`, `RelicVaultMBeanSpring` |
| [RelicVault](../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/core/RelicVault.java) | `RelicVaultMBeanSpring` |

## Related test entry points

- [dragon-rider/dragon-rider-citadel-watch/src/test/java/org/dragonrider/citadelwatch/DRAGONRIDERMBeanTest.java](../../../../../test/java/org/dragonrider/citadelwatch/DRAGONRIDERMBeanTest.java).
