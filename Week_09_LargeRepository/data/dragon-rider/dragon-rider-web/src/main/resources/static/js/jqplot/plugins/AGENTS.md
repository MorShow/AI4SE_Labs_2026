<!-- Hierarchical repository guide. Keep paths and responsibilities aligned with the source. -->
# Agent guide: dragon-rider/dragon-rider-web/src/main/resources/static/js/jqplot/plugins

Bundled jqPlot rendering, axes, interaction, and parsing plugins used by the console chart library.

Parent context: [../AGENTS.md](../AGENTS.md). Owning module: [dragon-rider-web](../../../../../../../AGENTS.md). Project overview: [architecture/build guide](../../../../../../../../AGENTS.md).

This is a leaf directory; there are no child directories in the inspected snapshot.

## Direct files

| File | Responsibility and useful details |
| --- | --- |
| [jqplot.barRenderer.min.js](jqplot.barRenderer.min.js) | Bundled third-party browser JavaScript (minified distribution); preserve library/plugin load order. |
| [jqplot.BezierCurveRenderer.min.js](jqplot.BezierCurveRenderer.min.js) | Bundled third-party browser JavaScript (minified distribution); preserve library/plugin load order. |
| [jqplot.blockRenderer.min.js](jqplot.blockRenderer.min.js) | Bundled third-party browser JavaScript (minified distribution); preserve library/plugin load order. |
| [jqplot.bubbleRenderer.min.js](jqplot.bubbleRenderer.min.js) | Bundled third-party browser JavaScript (minified distribution); preserve library/plugin load order. |
| [jqplot.canvasAxisLabelRenderer.min.js](jqplot.canvasAxisLabelRenderer.min.js) | Bundled third-party browser JavaScript (minified distribution); preserve library/plugin load order. |
| [jqplot.canvasAxisTickRenderer.min.js](jqplot.canvasAxisTickRenderer.min.js) | Bundled third-party browser JavaScript (minified distribution); preserve library/plugin load order. |
| [jqplot.canvasOverlay.min.js](jqplot.canvasOverlay.min.js) | Bundled third-party browser JavaScript (minified distribution); preserve library/plugin load order. |
| [jqplot.canvasTextRenderer.min.js](jqplot.canvasTextRenderer.min.js) | Bundled third-party browser JavaScript (minified distribution); preserve library/plugin load order. |
| [jqplot.categoryAxisRenderer.min.js](jqplot.categoryAxisRenderer.min.js) | Bundled third-party browser JavaScript (minified distribution); preserve library/plugin load order. |
| [jqplot.ciParser.min.js](jqplot.ciParser.min.js) | Bundled third-party browser JavaScript (minified distribution); preserve library/plugin load order. |
| [jqplot.cursor.min.js](jqplot.cursor.min.js) | Bundled third-party browser JavaScript (minified distribution); preserve library/plugin load order. |
| [jqplot.dateAxisRenderer.min.js](jqplot.dateAxisRenderer.min.js) | Bundled third-party browser JavaScript (minified distribution); preserve library/plugin load order. |
| [jqplot.donutRenderer.min.js](jqplot.donutRenderer.min.js) | Bundled third-party browser JavaScript (minified distribution); preserve library/plugin load order. |
| [jqplot.dragable.min.js](jqplot.dragable.min.js) | Bundled third-party browser JavaScript (minified distribution); preserve library/plugin load order. |
| [jqplot.enhancedLegendRenderer.min.js](jqplot.enhancedLegendRenderer.min.js) | Bundled third-party browser JavaScript (minified distribution); preserve library/plugin load order. |
| [jqplot.funnelRenderer.min.js](jqplot.funnelRenderer.min.js) | Bundled third-party browser JavaScript (minified distribution); preserve library/plugin load order. |
| [jqplot.highlighter.min.js](jqplot.highlighter.min.js) | Bundled third-party browser JavaScript (minified distribution); preserve library/plugin load order. |
| [jqplot.json2.min.js](jqplot.json2.min.js) | Bundled third-party browser JavaScript (minified distribution); preserve library/plugin load order. |
| [jqplot.logAxisRenderer.min.js](jqplot.logAxisRenderer.min.js) | Bundled third-party browser JavaScript (minified distribution); preserve library/plugin load order. |
| [jqplot.mekkoAxisRenderer.min.js](jqplot.mekkoAxisRenderer.min.js) | Bundled third-party browser JavaScript (minified distribution); preserve library/plugin load order. |
| [jqplot.mekkoRenderer.min.js](jqplot.mekkoRenderer.min.js) | Bundled third-party browser JavaScript (minified distribution); preserve library/plugin load order. |
| [jqplot.meterGaugeRenderer.min.js](jqplot.meterGaugeRenderer.min.js) | Bundled third-party browser JavaScript (minified distribution); preserve library/plugin load order. |
| [jqplot.mobile.min.js](jqplot.mobile.min.js) | Bundled third-party browser JavaScript (minified distribution); preserve library/plugin load order. |
| [jqplot.ohlcRenderer.min.js](jqplot.ohlcRenderer.min.js) | Bundled third-party browser JavaScript (minified distribution); preserve library/plugin load order. |
| [jqplot.pieRenderer.min.js](jqplot.pieRenderer.min.js) | Bundled third-party browser JavaScript (minified distribution); preserve library/plugin load order. |
| [jqplot.pointLabels.min.js](jqplot.pointLabels.min.js) | Bundled third-party browser JavaScript (minified distribution); preserve library/plugin load order. |
| [jqplot.pyramidAxisRenderer.min.js](jqplot.pyramidAxisRenderer.min.js) | Bundled third-party browser JavaScript (minified distribution); preserve library/plugin load order. |
| [jqplot.pyramidGridRenderer.min.js](jqplot.pyramidGridRenderer.min.js) | Bundled third-party browser JavaScript (minified distribution); preserve library/plugin load order. |
| [jqplot.pyramidRenderer.min.js](jqplot.pyramidRenderer.min.js) | Bundled third-party browser JavaScript (minified distribution); preserve library/plugin load order. |
| [jqplot.trendline.min.js](jqplot.trendline.min.js) | Bundled third-party browser JavaScript (minified distribution); preserve library/plugin load order. |

## Change guidance

- Edit project styles/scripts with the consuming templates/controllers in view. Keep bundled library files and dependent plugins compatible.
- Preserve asset paths and load order; there is no separate frontend package manifest or bundler in this snapshot.
