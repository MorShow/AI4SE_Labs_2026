<!-- Hierarchical repository guide. Keep paths and responsibilities aligned with the source. -->
# Agent guide: dragon-rider/dragon-rider-core/src/main/java/org/dragonrider/strategy/el

Boolean feature-expression strategy, expression tree nodes/operators, and parsing.

Parent context: [../AGENTS.md](../AGENTS.md). Owning module: [dragon-rider-core](../../../../../../../AGENTS.md). Project overview: [architecture/build guide](../../../../../../../../AGENTS.md).

This is a leaf directory; there are no child directories in the inspected snapshot.

## Direct files

| File | Responsibility and useful details |
| --- | --- |
| [ExpressionFlipStrategy.java](ExpressionFlipStrategy.java) | Strategy that evaluates a boolean expression referencing other feature flags. Methods: `init`, `evaluate`. |
| [ExpressionNode.java](ExpressionNode.java) | Node in the parsed boolean feature-expression tree. Methods: `evalue`. 7 distinct public/protected method names in total. |
| [ExpressionOperator.java](ExpressionOperator.java) | Supported boolean expression operators. Methods: `getChar`. |
| [ExpressionParser.java](ExpressionParser.java) | Parses feature expressions with grouping and boolean operators into an expression tree. Methods: `parseExpression`. 3 distinct public/protected method names in total. |
| [package-info.java](package-info.java) | Package declaration/documentation; no executable class is declared. |

## Change guidance

- Keep init-parameter names and evaluate behavior aligned with XML configuration and strategy tests. RevolvingDoctrine is the shared base class.

## Related project types imported here

| Type | Local consumers |
| --- | --- |
| [Feature](../../core/Feature.java) | `ExpressionFlipStrategy` |
| [RelicVault](../../core/RelicVault.java) | `ExpressionFlipStrategy` |
| [ToggleContext](../../core/ToggleContext.java) | `ExpressionFlipStrategy` |
| [RevolvingDoctrine](../RevolvingDoctrine.java) | `ExpressionFlipStrategy` |

## Related test entry points

- [dragon-rider/dragon-rider-core/src/test/java/org/dragonrider/test/strategy/el/ExpressionParserTest.java](../../../../../../test/java/org/dragonrider/test/strategy/el/ExpressionParserTest.java).
