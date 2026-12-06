<!-- Hierarchical repository guide. Keep paths and responsibilities aligned with the source. -->
# Agent guide: dragon-rider/dragon-rider-core/src/main/java/org/dragonrider/exception

Domain exceptions for missing or duplicate features/properties/groups, invalid property types, and persistence/audit access failures.

Parent context: [../AGENTS.md](../AGENTS.md). Owning module: [dragon-rider-core](../../../../../../AGENTS.md). Project overview: [architecture/build guide](../../../../../../../AGENTS.md).

This is a leaf directory; there are no child directories in the inspected snapshot.

## Direct files

| File | Responsibility and useful details |
| --- | --- |
| [AuditAccessException.java](AuditAccessException.java) | Domain exception for audit access conditions. |
| [FeatureAccessException.java](FeatureAccessException.java) | Domain exception for feature access conditions. |
| [FeatureAlreadyExistException.java](FeatureAlreadyExistException.java) | Domain exception for feature already exist conditions. |
| [FeatureNotFoundException.java](FeatureNotFoundException.java) | Domain exception for feature not found conditions. |
| [GroupNotFoundException.java](GroupNotFoundException.java) | Domain exception for group not found conditions. |
| [InvalidPropertyTypeException.java](InvalidPropertyTypeException.java) | Domain exception for invalid property type conditions. |
| [package-info.java](package-info.java) | Package declaration/documentation; no executable class is declared. |
| [PropertyAccessException.java](PropertyAccessException.java) | Domain exception for property access conditions. |
| [PropertyAlreadyExistException.java](PropertyAlreadyExistException.java) | Domain exception for property already exist conditions. |
| [PropertyNotFoundException.java](PropertyNotFoundException.java) | Domain exception for property not found conditions. |

## Change guidance

- Follow the existing module extension contracts and reuse its helpers/configuration. Related project types imported here are linked below.
