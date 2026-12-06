<!-- Hierarchical repository guide. Keep paths and responsibilities aligned with the source. -->
# Agent guide: dragon-rider/dragon-rider-web/src/main/resources/static

Browser assets served by StaticResourceController: CSS, JavaScript, images, and fonts.

Parent context: [../AGENTS.md](../AGENTS.md). Owning module: [dragon-rider-web](../../../../AGENTS.md). Project overview: [architecture/build guide](../../../../../AGENTS.md).

## Immediate subdirectories

| Child guide | Responsibility | Original files below |
| --- | --- | ---: |
| [css/](css/AGENTS.md) | Console styles plus bundled Bootstrap, DataTables, date-picker, and icon stylesheets. | 7 |
| [font/](font/AGENTS.md) | Font Awesome font files in multiple browser formats. | 7 |
| [img/](img/AGENTS.md) | Console HTML templates, localization bundles, embedded CSS/JavaScript, example configuration, and the static/views/META-INF resource trees. | 43 |
| [js/](js/AGENTS.md) | Console behavior and HTTP-client JavaScript plus bundled Bootstrap, DataTables, jQuery, and jqPlot dependencies. | 40 |

There are no direct source/resource files here; implementation files are in the child directories listed above.

## Change guidance

- Keep runtime resource names, schema URLs, and Java consumer expectations aligned; resources are packaged on the module classpath.
