<!-- Hierarchical repository guide. Keep paths and responsibilities aligned with the source. -->
# Agent guide: dragon-rider/dragon-rider-rune-ward/src/main/resources/META-INF

Spring namespace-handler and schema-location registrations; keep them aligned with the XSD and namespace parser classes.

Parent context: [../AGENTS.md](../AGENTS.md). Owning module: [dragon-rider-rune-ward](../../../../AGENTS.md). Project overview: [architecture/build guide](../../../../../AGENTS.md).

This is a leaf directory; there are no child directories in the inspected snapshot.

## Direct files

| File | Responsibility and useful details |
| --- | --- |
| [spring.handlers](spring.handlers) | Maps the Spring XML namespace to its Java NamespaceHandler class. |
| [spring.schemas](spring.schemas) | Maps public Spring schema URLs to bundled XSD resources. |

## Change guidance

- Keep runtime resource names, schema URLs, and Java consumer expectations aligned; resources are packaged on the module classpath.
