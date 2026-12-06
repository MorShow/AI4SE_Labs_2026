<!-- Hierarchical repository guide. Keep paths and responsibilities aligned with the source. -->
# Agent guide: dragon-rider/dragon-rider-store-willow-ledger/src/test/java/org/dragonrider

Test package and support fixtures for spring JdbcTemplate persistence: TreasuryLedger stores features, CustodyLedger stores properties, and AuditLedger stores audit events.

Parent context: [../AGENTS.md](../AGENTS.md). Owning module: [dragon-rider-store-willow-ledger](../../../../../AGENTS.md). Project overview: [architecture/build guide](../../../../../../AGENTS.md).

## Immediate subdirectories

| Child guide | Responsibility | Original files below |
| --- | --- | ---: |
| [test/](test/AGENTS.md) | Test package and support fixtures for spring JdbcTemplate persistence: TreasuryLedger stores features, CustodyLedger stores properties, and AuditLedger stores audit events. | 10 |

There are no direct source/resource files here; implementation files are in the child directories listed above.

## Change guidance

- Reuse the module test setup and shared contract superclasses; inspect inherited tests as well as local @Test methods.
- Keep referenced XML, SQL, properties, or backend fixtures aligned with test initialization. Integration naming and lifecycle are described in the module/project guides.
