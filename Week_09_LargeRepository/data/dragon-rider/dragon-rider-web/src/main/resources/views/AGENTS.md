<!-- Hierarchical repository guide. Keep paths and responsibilities aligned with the source. -->
# Agent guide: dragon-rider/dragon-rider-web/src/main/resources/views

Thymeleaf console pages and reusable fragments for feature/property administration, status, audit, and usage charts.

Parent context: [../AGENTS.md](../AGENTS.md). Owning module: [dragon-rider-web](../../../../AGENTS.md). Project overview: [architecture/build guide](../../../../../AGENTS.md).

This is a leaf directory; there are no child directories in the inspected snapshot.

## Direct files

| File | Responsibility and useful details |
| --- | --- |
| [view-404.html](view-404.html) | Thymeleaf console page/fragment for `404`; keep template variables aligned with controllers and localization keys. |
| [view-audit.html](view-audit.html) | Thymeleaf console page/fragment for `audit`; keep template variables aligned with controllers and localization keys. |
| [view-features.html](view-features.html) | Thymeleaf console page/fragment for `features`; keep template variables aligned with controllers and localization keys. |
| [view-featureUsage.html](view-featureUsage.html) | Thymeleaf console page/fragment for `featureUsage`; keep template variables aligned with controllers and localization keys. |
| [view-header.html](view-header.html) | Thymeleaf console page/fragment for `header`; keep template variables aligned with controllers and localization keys. |
| [view-home.html](view-home.html) | Thymeleaf console page/fragment for `home`; keep template variables aligned with controllers and localization keys. |
| [view-infos.html](view-infos.html) | Thymeleaf console page/fragment for `infos`; keep template variables aligned with controllers and localization keys. |
| [view-messages.html](view-messages.html) | Thymeleaf console page/fragment for `messages`; keep template variables aligned with controllers and localization keys. |
| [view-modal-features.html](view-modal-features.html) | Thymeleaf console page/fragment for `modal-features`; keep template variables aligned with controllers and localization keys. |
| [view-modal-home.html](view-modal-home.html) | Thymeleaf console page/fragment for `modal-home`; keep template variables aligned with controllers and localization keys. |
| [view-modal-properties.html](view-modal-properties.html) | Thymeleaf console page/fragment for `modal-properties`; keep template variables aligned with controllers and localization keys. |
| [view-navbar.html](view-navbar.html) | Thymeleaf console page/fragment for `navbar`; keep template variables aligned with controllers and localization keys. |
| [view-properties.html](view-properties.html) | Thymeleaf console page/fragment for `properties`; keep template variables aligned with controllers and localization keys. |
| [view-settings.html](view-settings.html) | Thymeleaf console page/fragment for `settings`; keep template variables aligned with controllers and localization keys. |
| [view-timeSeries.html](view-timeSeries.html) | Thymeleaf console page/fragment for `timeSeries`; keep template variables aligned with controllers and localization keys. |

## Change guidance

- Match Thymeleaf variables, form parameters, routes, and message keys with the Java controller and localization bundles.
