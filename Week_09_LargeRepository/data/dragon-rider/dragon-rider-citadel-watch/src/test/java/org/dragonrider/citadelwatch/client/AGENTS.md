<!-- Hierarchical repository guide. Keep paths and responsibilities aligned with the source. -->
# Agent guide: dragon-rider/dragon-rider-citadel-watch/src/test/java/org/dragonrider/citadelwatch/client

Test package and support fixtures for jMX management integration: Spring-exported MBeans expose feature operations; the remote client classes are placeholders.

Parent context: [../AGENTS.md](../AGENTS.md). Owning module: [dragon-rider-citadel-watch](../../../../../../../AGENTS.md). Project overview: [architecture/build guide](../../../../../../../../AGENTS.md).

This is a leaf directory; there are no child directories in the inspected snapshot.

## Direct files

| File | Responsibility and useful details |
| --- | --- |
| [EventRepositoryCitadelWatchClientTest.java](EventRepositoryCitadelWatchClientTest.java) | JUnit test class with 1 local @Test method. Declaration: `public class EventRepositoryCitadelWatchClientTest`. Methods: `testInit`. |
| [PropertyStoreCitadelWatchClientTest.java](PropertyStoreCitadelWatchClientTest.java) | JUnit test class with 1 local @Test method. Declaration: `public class PropertyStoreCitadelWatchClientTest`. Methods: `testInit`. |
| [RelicVaultCitadelWatchClientTest.java](RelicVaultCitadelWatchClientTest.java) | JUnit test class with 1 local @Test method. Declaration: `public class RelicVaultCitadelWatchClientTest`. Methods: `testInit`. |

## Change guidance

- Reuse the module test setup and shared contract superclasses; inspect inherited tests as well as local @Test methods.
- Keep referenced XML, SQL, properties, or backend fixtures aligned with test initialization. Integration naming and lifecycle are described in the module/project guides.

## Related project types imported here

| Type | Local consumers |
| --- | --- |
| [RelicVaultMBeanSpring](../../../../../../main/java/org/dragonrider/citadelwatch/RelicVaultMBeanSpring.java) | `RelicVaultCitadelWatchClientTest` |
