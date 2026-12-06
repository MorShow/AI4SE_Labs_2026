<!-- Hierarchical repository guide. Keep paths and responsibilities aligned with the source. -->
# Agent guide: dragon-rider/dragon-rider-core/src/test/java/org/dragonrider/lab

Test package for experimental property-driven feature/context/strategy fixtures outside the public production API in dragon-rider-core.

Parent context: [../AGENTS.md](../AGENTS.md). Owning module: [dragon-rider-core](../../../../../../AGENTS.md). Project overview: [architecture/build guide](../../../../../../../AGENTS.md).

This is a leaf directory; there are no child directories in the inspected snapshot.

## Direct files

| File | Responsibility and useful details |
| --- | --- |
| [ConditionalProperty.java](ConditionalProperty.java) | Test fixture, example, or helper used by this module tests. Declaration: `public abstract class ConditionalProperty<T> extends Property<T>`. Methods: `getValue`. |
| [PropertyEvaluationStrategy.java](PropertyEvaluationStrategy.java) | Test fixture, example, or helper used by this module tests. Declaration: `public interface PropertyEvaluationStrategy<T>`. |
| [PropertyExecutionContext.java](PropertyExecutionContext.java) | Test fixture, example, or helper used by this module tests. Declaration: `public class PropertyExecutionContext`. Methods: `containsKey`, `addValue`, `putString`, `putBoolean`, `putDate`, `putInt`, `putDouble`. 13 distinct public/protected method names in total. |
| [PropertyFeature.java](PropertyFeature.java) | Test fixture, example, or helper used by this module tests. Declaration: `public class PropertyFeature extends Property < Feature >`. Methods: `fromString`. Source includes TODO/FIXME notes. |
| [RelicVaultOverPropertyStore.java](RelicVaultOverPropertyStore.java) | Test fixture, example, or helper used by this module tests. Declaration: `public class RelicVaultOverPropertyStore extends AbstractRelicVault`. Methods: `enable`, `disable`, `exist`, `create`, `read`, `readAll`, `delete`, `update`, `grantRoleOnFeature`, `removeRoleFromFeature`. 20 distinct public/protected method names in total. Source includes TODO/FIXME notes. Empty or null-only bodies include `read`, `readAll`, `delete`, `update`, `grantRoleOnFeature`, `removeRoleFromFeature`; inspect whether they are intentional no-ops or unfinished operations. |

## Change guidance

- Reuse the module test setup and shared contract superclasses; inspect inherited tests as well as local @Test methods.
- Keep referenced XML, SQL, properties, or backend fixtures aligned with test initialization. Integration naming and lifecycle are described in the module/project guides.

## Related project types imported here

| Type | Local consumers |
| --- | --- |
| [Feature](../../../../../main/java/org/dragonrider/core/Feature.java) | `PropertyFeature`, `RelicVaultOverPropertyStore` |
| [Property](../../../../../main/java/org/dragonrider/property/Property.java) | `ConditionalProperty`, `PropertyEvaluationStrategy`, `PropertyFeature` |
| [PropertyStore](../../../../../main/java/org/dragonrider/property/store/PropertyStore.java) | `RelicVaultOverPropertyStore` |
| [AbstractRelicVault](../../../../../main/java/org/dragonrider/store/AbstractRelicVault.java) | `RelicVaultOverPropertyStore` |
