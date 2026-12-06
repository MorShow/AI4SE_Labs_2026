<!-- Hierarchical repository guide. Keep paths and responsibilities aligned with the source. -->
# Agent guide: dragon-rider/dragon-rider-web/src/main/java/org/dragonrider/web/utils

Web session/cookie utilities and file/image loading helpers.

Parent context: [../AGENTS.md](../AGENTS.md). Owning module: [dragon-rider-web](../../../../../../../AGENTS.md). Project overview: [architecture/build guide](../../../../../../../../AGENTS.md).

This is a leaf directory; there are no child directories in the inspected snapshot.

## Direct files

| File | Responsibility and useful details |
| --- | --- |
| [FileUtils.java](FileUtils.java) | Web resource/file and image loading, resizing, and byte/base64 conversion helpers. Methods: `loadFileAsString`, `loadFileAsStringWithBuffer`, `loadAndResizeImageAsBase64`, `loadAndResizeImageAsByteArray`, `loadAndResizeImage`, `loadFileAsOutputStream`, `loadFileAsByteArray`. 8 distinct public/protected method names in total. Empty or null-only bodies include `catch`; inspect whether they are intentional no-ops or unfinished operations. |
| [WebUtils.java](WebUtils.java) | Cookie, session id, and session-attribute helpers. Methods: `getCookie`, `getSessionId`, `getSessionAttribute`, `setSessionAttribute`. |

## Change guidance

- Follow the existing module extension contracts and reuse its helpers/configuration. Related project types imported here are linked below.

## Related project types imported here

| Type | Local consumers |
| --- | --- |
| [Util](../../../../../../../../dragon-rider-core/src/main/java/org/dragonrider/utils/Util.java) | `WebUtils` |
