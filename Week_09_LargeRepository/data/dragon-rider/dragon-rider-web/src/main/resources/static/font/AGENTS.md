<!-- Hierarchical repository guide. Keep paths and responsibilities aligned with the source. -->
# Agent guide: dragon-rider/dragon-rider-web/src/main/resources/static/font

Font Awesome font files in multiple browser formats.

Parent context: [../AGENTS.md](../AGENTS.md). Owning module: [dragon-rider-web](../../../../../AGENTS.md). Project overview: [architecture/build guide](../../../../../../AGENTS.md).

This is a leaf directory; there are no child directories in the inspected snapshot.

## Direct files

| File | Responsibility and useful details |
| --- | --- |
| [fontawesome-webfont.eot](fontawesome-webfont.eot) | Bundled icon/font asset; preserve relative font references in the matching CSS. |
| [fontawesome-webfont.svg](fontawesome-webfont.svg) | Bundled icon/font asset; preserve relative font references in the matching CSS. |
| [fontawesome-webfont.svgz](fontawesome-webfont.svgz) | Bundled icon/font asset; preserve relative font references in the matching CSS. |
| [fontawesome-webfont.ttf](fontawesome-webfont.ttf) | Bundled icon/font asset; preserve relative font references in the matching CSS. |
| [fontawesome-webfont.woff](fontawesome-webfont.woff) | Bundled icon/font asset; preserve relative font references in the matching CSS. |
| [fontawesome-webfontd41d.eot](fontawesome-webfontd41d.eot) | Bundled icon/font asset; preserve relative font references in the matching CSS. |
| [FontAwesome.otf](FontAwesome.otf) | Bundled icon/font asset; preserve relative font references in the matching CSS. |

## Change guidance

- Edit project styles/scripts with the consuming templates/controllers in view. Keep bundled library files and dependent plugins compatible.
- Preserve asset paths and load order; there is no separate frontend package manifest or bundler in this snapshot.
