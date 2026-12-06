<!-- Hierarchical repository guide. Keep paths and responsibilities aligned with the source. -->
# Agent guide: dragon-rider/dragon-rider-web/src/main/resources

Console HTML templates, localization bundles, embedded CSS/JavaScript, example configuration, and the static/views/META-INF resource trees.

Parent context: [../AGENTS.md](../AGENTS.md). Owning module: [dragon-rider-web](../../../AGENTS.md). Project overview: [architecture/build guide](../../../../AGENTS.md).

## Immediate subdirectories

| Child guide | Responsibility | Original files below |
| --- | --- | ---: |
| [META-INF/](META-INF/AGENTS.md) | Packaged metadata for the JSP feature tag library. | 1 |
| [static/](static/AGENTS.md) | Browser assets served by StaticResourceController: CSS, JavaScript, images, and fonts. | 97 |
| [views/](views/AGENTS.md) | Thymeleaf console pages and reusable fragments for feature/property administration, status, audit, and usage charts. | 15 |

## Direct files

| File | Responsibility and useful details |
| --- | --- |
| [dragon-rider-embedded.css](dragon-rider-embedded.css) | Project console stylesheet; selectors are coupled to the HTML templates and rendered console. |
| [dragon-rider-embedded.js](dragon-rider-embedded.js) | Project console JavaScript for browser behavior or API requests; inspect endpoints and DOM selectors alongside Java controllers/templates. |
| [dragon-rider-messages.properties](dragon-rider-messages.properties) | Console localization bundle (default); preserve message keys used by templates/renderers. |
| [dragon-rider-messages_de.properties](dragon-rider-messages_de.properties) | Console localization bundle (de); preserve message keys used by templates/renderers. |
| [dragon-rider-messages_en.properties](dragon-rider-messages_en.properties) | Console localization bundle (en); preserve message keys used by templates/renderers. |
| [dragon-rider-messages_es.properties](dragon-rider-messages_es.properties) | Console localization bundle (es); preserve message keys used by templates/renderers. |
| [dragon-rider-messages_fr.properties](dragon-rider-messages_fr.properties) | Console localization bundle (fr); preserve message keys used by templates/renderers. |
| [dragon-rider-messages_ja.properties](dragon-rider-messages_ja.properties) | Console localization bundle (ja); preserve message keys used by templates/renderers. |
| [dragon-rider-messages_pt_BR.properties](dragon-rider-messages_pt_BR.properties) | Console localization bundle (pt_BR); preserve message keys used by templates/renderers. |
| [dragon-rider-monitoring.html](dragon-rider-monitoring.html) | Embedded-console HTML template; keep placeholders aligned with ConsoleRenderer. |
| [dragon-rider-template.html](dragon-rider-template.html) | Embedded-console HTML template; keep placeholders aligned with ConsoleRenderer. |
| [dragon-rider.xml](dragon-rider.xml) | Feature/property XML configuration fixture; 12 feature elements and 19 property elements. |
| [jetty.xml](jetty.xml) | XML configuration resource with root element `New`. |

## Change guidance

- Keep runtime resource names, schema URLs, and Java consumer expectations aligned; resources are packaged on the module classpath.
