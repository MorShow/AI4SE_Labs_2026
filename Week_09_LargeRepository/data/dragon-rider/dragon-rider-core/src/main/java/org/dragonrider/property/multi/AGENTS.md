<!-- Hierarchical repository guide. Keep paths and responsibilities aligned with the source. -->
# Agent guide: dragon-rider/dragon-rider-core/src/main/java/org/dragonrider/property/multi

Abstract collection-valued properties implementing list, set, map, and shared multivalue behavior.

Parent context: [../AGENTS.md](../AGENTS.md). Owning module: [dragon-rider-core](../../../../../../../AGENTS.md). Project overview: [architecture/build guide](../../../../../../../../AGENTS.md).

This is a leaf directory; there are no child directories in the inspected snapshot.

## Direct files

| File | Responsibility and useful details |
| --- | --- |
| [AbstractPropertyList.java](AbstractPropertyList.java) | Shared property abstraction: `public abstract class AbstractPropertyList < T > extends AbstractPropertyMultiValued< T, List <T>> implements List<T>`. Methods: `fromString`, `addAll`, `add`, `remove`, `indexOf`, `lastIndexOf`, `listIterator`, `subList`. 10 distinct public/protected method names in total. |
| [AbstractPropertyMap.java](AbstractPropertyMap.java) | Shared property abstraction: `public abstract class AbstractPropertyMap < T, M extends Map<String, ? extends T>> extends Property < M > implements Map< String, T >`. Methods: `value`, `size`, `containsKey`, `containsValue`, `remove`, `clear`, `keySet`. 9 distinct public/protected method names in total. |
| [AbstractPropertyMultiValued.java](AbstractPropertyMultiValued.java) | Shared property abstraction: `public abstract class AbstractPropertyMultiValued < T, C extends Collection< T >> extends Property < C > implements Collection< T >`. Methods: `fromString`, `add`, `addAll`, `size`, `contains`, `iterator`, `toArray`, `remove`, `containsAll`, `removeAll`. 15 distinct public/protected method names in total. |
| [AbstractPropertySet.java](AbstractPropertySet.java) | Shared property abstraction: `public abstract class AbstractPropertySet < T > extends AbstractPropertyMultiValued< T, Set <T>> implements Set < T >`. Methods: `fromString`. |
| [package-info.java](package-info.java) | Package declaration/documentation; no executable class is declared. |

## Change guidance

- Follow the existing module extension contracts and reuse its helpers/configuration. Related project types imported here are linked below.

## Related project types imported here

| Type | Local consumers |
| --- | --- |
| [Property](../Property.java) | `AbstractPropertyMap`, `AbstractPropertyMultiValued` |
