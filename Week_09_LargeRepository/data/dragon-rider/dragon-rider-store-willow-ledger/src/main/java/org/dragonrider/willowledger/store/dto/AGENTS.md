<!-- Hierarchical repository guide. Keep paths and responsibilities aligned with the source. -->
# Agent guide: dragon-rider/dragon-rider-store-willow-ledger/src/main/java/org/dragonrider/willowledger/store/dto

Hit-count projection data used by audit aggregation queries.

Parent context: [../AGENTS.md](../AGENTS.md). Owning module: [dragon-rider-store-willow-ledger](../../../../../../../../AGENTS.md). Project overview: [architecture/build guide](../../../../../../../../../AGENTS.md).

This is a leaf directory; there are no child directories in the inspected snapshot.

## Direct files

| File | Responsibility and useful details |
| --- | --- |
| [HitCountDto.java](HitCountDto.java) | Serializable projection for grouped audit hit-count query results. Methods: `getColumnName`, `setColumnName`, `getHitcount`, `setHitcount`. |

## Change guidance

- Preserve the core persistence contract and representation shape for feature permissions, groups, strategies, and custom properties.
- Use existing adapter contract suites from dragon-rider-test. Inspect stub/null-return paths before relying on an operation.

## Related project types imported here

| Type | Local consumers |
| --- | --- |
| [MutableHitCount](../../../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/audit/MutableHitCount.java) | `HitCountDto` |
