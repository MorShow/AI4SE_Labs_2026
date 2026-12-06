<!-- Hierarchical repository guide. Keep paths and responsibilities aligned with the source. -->
# Agent guide: dragon-rider/dragon-rider-security-spring/src/test/resources

Test classpath fixtures for dragon-rider-security-spring: configuration, datasets, and any local backend/schema setup used by its Java tests.

Parent context: [../AGENTS.md](../AGENTS.md). Owning module: [dragon-rider-security-spring](../../../AGENTS.md). Project overview: [architecture/build guide](../../../../AGENTS.md).

This is a leaf directory; there are no child directories in the inspected snapshot.

## Direct files

| File | Responsibility and useful details |
| --- | --- |
| [applicationContext-dragon-rider-security.xml](applicationContext-dragon-rider-security.xml) | Spring bean-wiring fixture: `dragon-rider`, `org.dragon-rider.store.InMemoryRelicVault`, `org.dragon-rider.security.SpringSecurityAuthorisationManager`. |
| [logback.xml](logback.xml) | Logging configuration for test execution. |
| [test-dragon-rider-security-spring.xml](test-dragon-rider-security-spring.xml) | Feature/property XML configuration fixture; 2 feature elements and 0 property elements. |

## Change guidance

- Reuse the module test setup and shared contract superclasses; inspect inherited tests as well as local @Test methods.
- Keep referenced XML, SQL, properties, or backend fixtures aligned with test initialization. Integration naming and lifecycle are described in the module/project guides.
