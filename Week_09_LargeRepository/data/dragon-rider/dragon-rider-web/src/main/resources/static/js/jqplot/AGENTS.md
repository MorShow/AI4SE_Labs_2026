<!-- Hierarchical repository guide. Keep paths and responsibilities aligned with the source. -->
# Agent guide: dragon-rider/dragon-rider-web/src/main/resources/static/js/jqplot

Bundled jqPlot JavaScript/CSS chart library and its plugin directory.

Parent context: [../AGENTS.md](../AGENTS.md). Owning module: [dragon-rider-web](../../../../../../AGENTS.md). Project overview: [architecture/build guide](../../../../../../../AGENTS.md).

## Immediate subdirectories

| Child guide | Responsibility | Original files below |
| --- | --- | ---: |
| [plugins/](plugins/AGENTS.md) | Bundled jqPlot rendering, axes, interaction, and parsing plugins used by the console chart library. | 30 |

## Direct files

| File | Responsibility and useful details |
| --- | --- |
| [jquery.jqplot.min.css](jquery.jqplot.min.css) | Bundled library stylesheet for the console browser assets. |
| [jquery.jqplot.min.js](jquery.jqplot.min.js) | Bundled third-party browser JavaScript (minified distribution); preserve library/plugin load order. |

## Change guidance

- Edit project styles/scripts with the consuming templates/controllers in view. Keep bundled library files and dependent plugins compatible.
- Preserve asset paths and load order; there is no separate frontend package manifest or bundler in this snapshot.
