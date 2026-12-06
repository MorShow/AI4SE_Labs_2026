<!-- Hierarchical repository guide. Keep paths and responsibilities aligned with the source. -->
# Agent guide: dragon-rider/dragon-rider-web/src/main/resources/static/js

Console behavior and HTTP-client JavaScript plus bundled Bootstrap, DataTables, jQuery, and jqPlot dependencies.

Parent context: [../AGENTS.md](../AGENTS.md). Owning module: [dragon-rider-web](../../../../../AGENTS.md). Project overview: [architecture/build guide](../../../../../../AGENTS.md).

## Immediate subdirectories

| Child guide | Responsibility | Original files below |
| --- | --- | ---: |
| [jqplot/](jqplot/AGENTS.md) | Bundled jqPlot JavaScript/CSS chart library and its plugin directory. | 32 |
| [jquery/](jquery/AGENTS.md) | Bundled jQuery distributions used by the console browser assets. | 2 |

## Direct files

| File | Responsibility and useful details |
| --- | --- |
| [base.js](base.js) | Project console JavaScript for browser behavior or API requests; inspect endpoints and DOM selectors alongside Java controllers/templates. |
| [bootstrap-datetimepicker.min.js](bootstrap-datetimepicker.min.js) | Bundled third-party browser JavaScript (minified distribution); preserve library/plugin load order. |
| [bootstrap.js](bootstrap.js) | Bundled third-party browser JavaScript (distribution/source); preserve library/plugin load order. |
| [dragon-rider-client.js](dragon-rider-client.js) | Project console JavaScript for browser behavior or API requests; inspect endpoints and DOM selectors alongside Java controllers/templates. |
| [dragon-rider.js](dragon-rider.js) | Project console JavaScript for browser behavior or API requests; inspect endpoints and DOM selectors alongside Java controllers/templates. |
| [jquery.dataTables.min.js](jquery.dataTables.min.js) | Bundled third-party browser JavaScript (minified distribution); preserve library/plugin load order. |

## Change guidance

- Edit project styles/scripts with the consuming templates/controllers in view. Keep bundled library files and dependent plugins compatible.
- Preserve asset paths and load order; there is no separate frontend package manifest or bundler in this snapshot.
