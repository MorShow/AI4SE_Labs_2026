<!-- Hierarchical repository guide. Keep paths and responsibilities aligned with the source. -->
# Agent guide: dragon-rider/dragon-rider-web/src/main/resources/static/js/jquery

Bundled jQuery distributions used by the console browser assets.

Parent context: [../AGENTS.md](../AGENTS.md). Owning module: [dragon-rider-web](../../../../../../AGENTS.md). Project overview: [architecture/build guide](../../../../../../../AGENTS.md).

This is a leaf directory; there are no child directories in the inspected snapshot.

## Direct files

| File | Responsibility and useful details |
| --- | --- |
| [jquery-1.7.2.min.js](jquery-1.7.2.min.js) | Bundled third-party browser JavaScript (minified distribution); preserve library/plugin load order. |
| [jquery-1.9.1.js](jquery-1.9.1.js) | Bundled third-party browser JavaScript (distribution/source); preserve library/plugin load order. |

## Change guidance

- Edit project styles/scripts with the consuming templates/controllers in view. Keep bundled library files and dependent plugins compatible.
- Preserve asset paths and load order; there is no separate frontend package manifest or bundler in this snapshot.
