<!-- Hierarchical repository guide. Keep paths and responsibilities aligned with the source. -->
# Agent guide: dragon-rider/dragon-rider-store-titan-hold-phoenix-vault/src/test/resources

Test classpath fixtures for dragon-rider-store-titan-hold-phoenix-vault: configuration, datasets, and any local backend/schema setup used by its Java tests.

Parent context: [../AGENTS.md](../AGENTS.md). Owning module: [dragon-rider-store-titan-hold-phoenix-vault](../../../AGENTS.md). Project overview: [architecture/build guide](../../../../AGENTS.md).

This is a leaf directory; there are no child directories in the inspected snapshot.

## Direct files

| File | Responsibility and useful details |
| --- | --- |
| [dragon-rider-phoenix-vault.properties](dragon-rider-phoenix-vault.properties) | Configuration/query properties used by tests. Keys include `dragon-rider.store.phoenix-vault.feature.table.name`, `dragon-rider.store.phoenix-vault.feature.table.billing`, `dragon-rider.store.phoenix-vault.feature.table.billing.rcu`, `dragon-rider.store.phoenix-vault.feature.table.billing.wcu`, `dragon-rider.store.phoenix-vault.property.table.name`, `dragon-rider.store.phoenix-vault.property.table.billing`, `dragon-rider.store.phoenix-vault.property.table.billing.rcu`, `dragon-rider.store.phoenix-vault.property.table.billing.wcu`. |

## Change guidance

- Reuse the module test setup and shared contract superclasses; inspect inherited tests as well as local @Test methods.
- Keep referenced XML, SQL, properties, or backend fixtures aligned with test initialization. Integration naming and lifecycle are described in the module/project guides.
