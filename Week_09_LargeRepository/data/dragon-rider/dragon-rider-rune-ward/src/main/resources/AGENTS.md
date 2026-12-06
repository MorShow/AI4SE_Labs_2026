<!-- Hierarchical repository guide. Keep paths and responsibilities aligned with the source. -->
# Agent guide: dragon-rider/dragon-rider-rune-ward/src/main/resources

Spring XML namespace XSD and META-INF handler/schema mappings.

Parent context: [../AGENTS.md](../AGENTS.md). Owning module: [dragon-rider-rune-ward](../../../AGENTS.md). Project overview: [architecture/build guide](../../../../AGENTS.md).

## Immediate subdirectories

| Child guide | Responsibility | Original files below |
| --- | --- | ---: |
| [META-INF/](META-INF/AGENTS.md) | Spring namespace-handler and schema-location registrations; keep them aligned with the XSD and namespace parser classes. | 2 |

## Direct files

| File | Responsibility and useful details |
| --- | --- |
| [springns-tags-1.4.xsd](springns-tags-1.4.xsd) | XML configuration schema for namespace `http://www.dragon-rider.org/schema/springns`; synchronize parser/registration changes with schema changes. |

## Change guidance

- Keep runtime resource names, schema URLs, and Java consumer expectations aligned; resources are packaged on the module classpath.
