<!-- Hierarchical repository guide. Keep paths and responsibilities aligned with the source. -->
# Agent guide: dragon-rider/dragon-rider-web/src/main/resources/static/img

Console HTML templates, localization bundles, embedded CSS/JavaScript, example configuration, and the static/views/META-INF resource trees.

Parent context: [../AGENTS.md](../AGENTS.md). Owning module: [dragon-rider-web](../../../../../AGENTS.md). Project overview: [architecture/build guide](../../../../../../AGENTS.md).

## Immediate subdirectories

| Child guide | Responsibility | Original files below |
| --- | --- | ---: |
| [db/](db/AGENTS.md) | Console HTML templates, localization bundles, embedded CSS/JavaScript, example configuration, and the static/views/META-INF resource trees. | 26 |
| [flags/](flags/AGENTS.md) | Console HTML templates, localization bundles, embedded CSS/JavaScript, example configuration, and the static/views/META-INF resource trees. | 5 |
| [icons/](icons/AGENTS.md) | Console HTML templates, localization bundles, embedded CSS/JavaScript, example configuration, and the static/views/META-INF resource trees. | 1 |
| [secu/](secu/AGENTS.md) | Console HTML templates, localization bundles, embedded CSS/JavaScript, example configuration, and the static/views/META-INF resource trees. | 2 |
| [strategy/](strategy/AGENTS.md) | Console HTML templates, localization bundles, embedded CSS/JavaScript, example configuration, and the static/views/META-INF resource trees. | 1 |

## Direct files

| File | Responsibility and useful details |
| --- | --- |
| [bodybg.png](bodybg.png) | Static image asset used by console rendering or the module documentation/site; preserve referenced filenames. |
| [btn_donate_LG.gif](btn_donate_LG.gif) | Static image asset used by console rendering or the module documentation/site; preserve referenced filenames. |
| [disabled.png](disabled.png) | Static image asset used by console rendering or the module documentation/site; preserve referenced filenames. |
| [dragon-rider.png](dragon-rider.png) | Static image asset used by console rendering or the module documentation/site; preserve referenced filenames. |
| [glyphicons-halflings-white.png](glyphicons-halflings-white.png) | Static image asset used by console rendering or the module documentation/site; preserve referenced filenames. |
| [glyphicons-halflings.png](glyphicons-halflings.png) | Static image asset used by console rendering or the module documentation/site; preserve referenced filenames. |
| [pixel.gif](pixel.gif) | Static image asset used by console rendering or the module documentation/site; preserve referenced filenames. |
| [subnavbg.png](subnavbg.png) | Static image asset used by console rendering or the module documentation/site; preserve referenced filenames. |

## Change guidance

- Edit project styles/scripts with the consuming templates/controllers in view. Keep bundled library files and dependent plugins compatible.
- Preserve asset paths and load order; there is no separate frontend package manifest or bundler in this snapshot.
