<!-- Hierarchical repository guide. Keep paths and responsibilities aligned with the source. -->
# Agent guide: dragon-rider/dragon-rider-core/src/main/java/org/dragonrider/audit/chart

Chart representation objects for bar, pie, and time-series monitoring results.

Parent context: [../AGENTS.md](../AGENTS.md). Owning module: [dragon-rider-core](../../../../../../../AGENTS.md). Project overview: [architecture/build guide](../../../../../../../../AGENTS.md).

This is a leaf directory; there are no child directories in the inspected snapshot.

## Direct files

| File | Responsibility and useful details |
| --- | --- |
| [AbstractChart.java](AbstractChart.java) | Shared serializable chart base containing a title. Methods: `getTitle`, `setTitle`. |
| [BarChart.java](BarChart.java) | Histogram/bar-chart representation with named chart series and JSON output. Methods: `toJson`. 3 distinct public/protected method names in total. |
| [package-info.java](package-info.java) | Package declaration/documentation; no executable class is declared. |
| [PieChart.java](PieChart.java) | Pie-chart representation containing labeled sectors and JSON output. Methods: `toJson`. 3 distinct public/protected method names in total. |
| [Serie.java](Serie.java) | Chart series/sector item with a label, value, and color. Methods: `toString`, `getLabel`, `setLabel`, `getValue`, `setValue`, `getColor`, `setColor`. |
| [TimeSeriesChart.java](TimeSeriesChart.java) | Time-slot and series representation that groups events for monitoring charts. Methods: `initSlots`, `addEvent`, `createNewSerie`. 10 distinct public/protected method names in total. |

## Change guidance

- Keep event action/type names, query time ranges, and repository aggregation semantics aligned. Preserve asynchronous publisher shutdown behavior when changing lifecycle code.

## Related project types imported here

| Type | Local consumers |
| --- | --- |
| [Event](../Event.java) | `TimeSeriesChart` |
| [MutableHitCount](../MutableHitCount.java) | `TimeSeriesChart` |
| [JsonUtils](../../utils/JsonUtils.java) | `TimeSeriesChart` |
