<!-- Hierarchical repository guide. Keep paths and responsibilities aligned with the source. -->
# Agent guide: dragon-rider/dragon-rider-web/src/main/resources/static/img/secu

Console HTML templates, localization bundles, embedded CSS/JavaScript, example configuration, and the static/views/META-INF resource trees.

Parent context: [../AGENTS.md](../AGENTS.md). Owning module: [dragon-rider-web](../../../../../../AGENTS.md). Project overview: [architecture/build guide](../../../../../../../AGENTS.md).

This is a leaf directory; there are no child directories in the inspected snapshot.

## Direct files

| File | Responsibility and useful details |
| --- | --- |
| [jhipster.png](jhipster.png) | Static image asset used by console rendering or the module documentation/site; preserve referenced filenames. |
| [SpringSecurity.png](SpringSecurity.png) | Static image asset used by console rendering or the module documentation/site; preserve referenced filenames. |

## Change guidance

- Edit project styles/scripts with the consuming templates/controllers in view. Keep bundled library files and dependent plugins compatible.
- Preserve asset paths and load order; there is no separate frontend package manifest or bundler in this snapshot.
