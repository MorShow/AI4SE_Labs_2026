<!-- Hierarchical repository guide. Keep paths and responsibilities aligned with the source. -->
# Agent guide: dragon-rider/dragon-rider-herald-hall/src/test/java/org/dragonrider/heraldhall

Test package and support fixtures for interactive command-line shell with Apache Commons CLI parsing, ANSI output, connection configuration, and feature administration.

Parent context: [../AGENTS.md](../AGENTS.md). Owning module: [dragon-rider-herald-hall](../../../../../../AGENTS.md). Project overview: [architecture/build guide](../../../../../../../AGENTS.md).

This is a leaf directory; there are no child directories in the inspected snapshot.

## Direct files

| File | Responsibility and useful details |
| --- | --- |
| [AbstractCommandLineTest.java](AbstractCommandLineTest.java) | Shared/inherited test support or fixture initialization; inspect the superclass for inherited tests. Declaration: `public abstract class AbstractCommandLineTest`. Methods: `assertOutputContains`, `init`, `cleanUpStreams`. |
| [AnsiTerminalTest.java](AnsiTerminalTest.java) | JUnit test class with 8 local @Test methods. Declaration: `public class AnsiTerminalTest`. Methods: `testInstance`, `testInstance2`, `testAnsi`, `testAnsiFore`, `testAnsiText`, `testOSUtil`, `print`, `simuMain`, `run`. Empty or null-only bodies include `catch`; inspect whether they are intentional no-ops or unfinished operations. |
| [ParserTest.java](ParserTest.java) | JUnit test class with 1 local @Test method. Declaration: `public class ParserTest`. Methods: `testParse`. |
| [TestConnected.java](TestConnected.java) | JUnit test class with 3 local @Test methods. Declaration: `public class TestConnected extends AbstractCommandLineTest`. Methods: `testCmdConnect`, `toJson`, `listAllPermissions`, `testInstance1`, `testInstance2`. 7 distinct public/protected method names in total. |
| [TestNotConnected.java](TestNotConnected.java) | JUnit test class with 9 local @Test methods. Declaration: `public class TestNotConnected extends AbstractCommandLineTest`. Methods: `testCmd`, `testCmdHelp`, `testCmdHelp2`, `testCmdList`, `testCmdls`, `testCmdInvalidWord`, `testCmdConnectInvalidEnv`, `testCmdConnectInvalidCredential`, `testCmdConnect`. |

## Change guidance

- Reuse the module test setup and shared contract superclasses; inspect inherited tests as well as local @Test methods.
- Keep referenced XML, SQL, properties, or backend fixtures aligned with test initialization. Integration naming and lifecycle are described in the module/project guides.

## Related project types imported here

| Type | Local consumers |
| --- | --- |
| [AuthorizationsManager](../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/security/AuthorizationsManager.java) | `TestConnected` |
| [AnsiBackGroundColor](../../../../../main/java/org/dragonrider/heraldhall/ansi/AnsiBackGroundColor.java) | `AnsiTerminalTest` |
| [AnsiForegroundColor](../../../../../main/java/org/dragonrider/heraldhall/ansi/AnsiForegroundColor.java) | `AnsiTerminalTest` |
| [AnsiTerminal](../../../../../main/java/org/dragonrider/heraldhall/ansi/AnsiTerminal.java) | `AnsiTerminalTest` |
| [AnsiTextAttribute](../../../../../main/java/org/dragonrider/heraldhall/ansi/AnsiTextAttribute.java) | `AnsiTerminalTest` |
| [OSSupported](../../../../../main/java/org/dragonrider/heraldhall/util/OSSupported.java) | `AnsiTerminalTest` |
| [OSUtil](../../../../../main/java/org/dragonrider/heraldhall/util/OSUtil.java) | `AnsiTerminalTest` |
