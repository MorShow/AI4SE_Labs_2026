<!-- Hierarchical repository guide. Keep paths and responsibilities aligned with the source. -->
# Agent guide: dragon-rider/dragon-rider-test/src/main/resources

Published shared XML feature dataset and logging configuration used by downstream adapter tests.

Parent context: [../AGENTS.md](../AGENTS.md). Owning module: [dragon-rider-test](../../../AGENTS.md). Project overview: [architecture/build guide](../../../../AGENTS.md).

This is a leaf directory; there are no child directories in the inspected snapshot.

## Direct files

| File | Responsibility and useful details |
| --- | --- |
| [logback-test.xml](logback-test.xml) | Logging configuration packaged with shared support resources. |
| [logback.xml](logback.xml) | Logging configuration packaged with shared support resources. |
| [test-dragon-rider-features.xml](test-dragon-rider-features.xml) | Feature/property XML configuration fixture; 5 feature elements and 21 property elements. |

## Change guidance

- Keep runtime resource names, schema URLs, and Java consumer expectations aligned; resources are packaged on the module classpath.
