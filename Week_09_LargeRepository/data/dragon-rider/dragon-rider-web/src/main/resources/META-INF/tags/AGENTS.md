<!-- Hierarchical repository guide. Keep paths and responsibilities aligned with the source. -->
# Agent guide: dragon-rider/dragon-rider-web/src/main/resources/META-INF/tags

JSP tag-library descriptor registering feature enable/disable tag classes.

Parent context: [../AGENTS.md](../AGENTS.md). Owning module: [dragon-rider-web](../../../../../AGENTS.md). Project overview: [architecture/build guide](../../../../../../AGENTS.md).

This is a leaf directory; there are no child directories in the inspected snapshot.

## Direct files

| File | Responsibility and useful details |
| --- | --- |
| [dragon-rider.tld](dragon-rider.tld) | JSP descriptor binding the enable/disable tags to their Java tag classes and attributes. |

## Change guidance

- Keep runtime resource names, schema URLs, and Java consumer expectations aligned; resources are packaged on the module classpath.
