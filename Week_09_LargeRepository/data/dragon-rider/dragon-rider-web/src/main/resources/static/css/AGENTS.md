<!-- Hierarchical repository guide. Keep paths and responsibilities aligned with the source. -->
# Agent guide: dragon-rider/dragon-rider-web/src/main/resources/static/css

Console styles plus bundled Bootstrap, DataTables, date-picker, and icon stylesheets.

Parent context: [../AGENTS.md](../AGENTS.md). Owning module: [dragon-rider-web](../../../../../AGENTS.md). Project overview: [architecture/build guide](../../../../../../AGENTS.md).

This is a leaf directory; there are no child directories in the inspected snapshot.

## Direct files

| File | Responsibility and useful details |
| --- | --- |
| [bootstrap-datetimepicker.min.css](bootstrap-datetimepicker.min.css) | Bundled library stylesheet for the console browser assets. |
| [bootstrap-responsive.min.css](bootstrap-responsive.min.css) | Bundled library stylesheet for the console browser assets. |
| [bootstrap.min.css](bootstrap.min.css) | Bundled library stylesheet for the console browser assets. |
| [dashboard.css](dashboard.css) | Project console stylesheet; selectors are coupled to the HTML templates and rendered console. |
| [font-awesome-3.2.1.css](font-awesome-3.2.1.css) | Bundled library stylesheet for the console browser assets. |
| [jquery.dataTables.min.css](jquery.dataTables.min.css) | Bundled library stylesheet for the console browser assets. |
| [style.css](style.css) | Project console stylesheet; selectors are coupled to the HTML templates and rendered console. |

## Change guidance

- Edit project styles/scripts with the consuming templates/controllers in view. Keep bundled library files and dependent plugins compatible.
- Preserve asset paths and load order; there is no separate frontend package manifest or bundler in this snapshot.
