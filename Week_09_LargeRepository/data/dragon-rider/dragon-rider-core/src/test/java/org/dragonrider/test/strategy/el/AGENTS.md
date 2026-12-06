<!-- Hierarchical repository guide. Keep paths and responsibilities aligned with the source. -->
# Agent guide: dragon-rider/dragon-rider-core/src/test/java/org/dragonrider/test/strategy/el

Test package for boolean expression parsing and evaluation in dragon-rider-core.

Parent context: [../AGENTS.md](../AGENTS.md). Owning module: [dragon-rider-core](../../../../../../../../AGENTS.md). Project overview: [architecture/build guide](../../../../../../../../../AGENTS.md).

This is a leaf directory; there are no child directories in the inspected snapshot.

## Direct files

| File | Responsibility and useful details |
| --- | --- |
| [ExpressionFlipStategyTest.java](ExpressionFlipStategyTest.java) | JUnit test class with 4 local @Test methods. Declaration: `public class ExpressionFlipStategyTest`. Methods: `testExpression`, `testEnableC`, `testEnableB`, `testExplicitevaluate`. |
| [ExpressionParserTest.java](ExpressionParserTest.java) | JUnit test class with 17 local @Test methods. Declaration: `public class ExpressionParserTest extends TestCase`. Methods: `testInit`, `testBlank`, `testExpresionA`, `testExpresionNotA`, `testExpresionAOrB`, `testExpresionAAndB`, `testOperateurPriority1`, `testOperateurPriorite2`, `testExpresionNot`, `testExpresionsWithParenthesis`. 17 distinct public/protected method names in total. |

## Change guidance

- Reuse the module test setup and shared contract superclasses; inspect inherited tests as well as local @Test methods.
- Keep referenced XML, SQL, properties, or backend fixtures aligned with test initialization. Integration naming and lifecycle are described in the module/project guides.

## Related project types imported here

| Type | Local consumers |
| --- | --- |
| [DragonRider](../../../../../../../main/java/org/dragonrider/DragonRider.java) | `ExpressionFlipStategyTest` |
| [ToggleContext](../../../../../../../main/java/org/dragonrider/core/ToggleContext.java) | `ExpressionFlipStategyTest` |
| [ExpressionFlipStrategy](../../../../../../../main/java/org/dragonrider/strategy/el/ExpressionFlipStrategy.java) | `ExpressionFlipStategyTest` |
| [ExpressionNode](../../../../../../../main/java/org/dragonrider/strategy/el/ExpressionNode.java) | `ExpressionParserTest` |
| [ExpressionOperator](../../../../../../../main/java/org/dragonrider/strategy/el/ExpressionOperator.java) | `ExpressionParserTest` |
| [ExpressionParser](../../../../../../../main/java/org/dragonrider/strategy/el/ExpressionParser.java) | `ExpressionParserTest` |
| [AssertDragonRider](../../../../../../../../../dragon-rider-test/src/main/java/org/dragonrider/test/AssertDragonRider.java) | `ExpressionFlipStategyTest` |
