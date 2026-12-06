<!-- Hierarchical repository guide. Keep paths and responsibilities aligned with the source. -->
# Agent guide: dragon-rider/dragon-rider-store-titan-hold-phoenix-vault

Partial AWS DynamoDB integration: an abstract table client, key constants, table-creation JSON, properties, and Maven site assets.

Parent context: [../AGENTS.md](../AGENTS.md). Project overview: [architecture/build guide](../AGENTS.md).

## Module relationships

- Parent build: [project architecture and build guide](../AGENTS.md).
- Maven artifact: `org.dragon-rider:dragon-rider-store-titan-hold-phoenix-vault`; declared/inherited version `1.8.3`.
- Reactor membership: listed in the parent POM.

PhoenixVaultClient is abstract; concrete feature/property/event stores and Java tests are absent. Configuration JSON describes DynamoDB tables; site pages and graphics document this partial module.

| Direct dependency | Scope | Local guide, when present |
| --- | --- | --- |
| `dragon-rider-core` | compile | [dragon-rider-core](../dragon-rider-core/AGENTS.md) |
| `dragon-rider-utils-json` | compile | [dragon-rider-utils-json](../dragon-rider-utils-json/AGENTS.md) |
| `aws-java-sdk-dynamodb` | compile | External artifact |
| `httpclient` | compile | External artifact |
| `slf4j-api` | compile | External artifact |
| `dragon-rider-test` | test | [dragon-rider-test](../dragon-rider-test/AGENTS.md) |
| `junit` | test | External artifact |
| `jcl-over-slf4j` | test | External artifact |
| `logback-classic` | test | External artifact |
| `mockito-core` | test | External artifact |
| `localstack-utils` | compile | External artifact |
| `spring-test` | test | External artifact |

## Implementation and test entry points

- [src/main/java/org/dragonrider/phoenixvault](src/main/java/org/dragonrider/phoenixvault/AGENTS.md): Backend connection, constants, mapping, or integration types. Partial AWS DynamoDB integration: an abstract table client, key constants, table-creation JSON, properties, and Maven site assets.

No Java test files are supplied in this module. Test resources or empty test directories may still be present.

For code changes, inspect the existing module tests and backend fixtures first. From the project directory, the unit-test selection pattern is `mvn -pl dragon-rider-store-titan-hold-phoenix-vault -am test -Dmaven.test.skip=false -DskipITs=true`; use `verify` with `-DskipITs=false` only when the integration setup is ready. These commands are unverified in this environment; see the parent guide for source-header side effects and snapshot build limitations.

## Immediate subdirectories

| Child guide | Responsibility | Original files below |
| --- | --- | ---: |
| [src/](src/AGENTS.md) | Maven source layout for dragon-rider-store-titan-hold-phoenix-vault, separating production code/resources, test fixtures, and any local documentation/license assets. | 8 |

## Direct files

| File | Responsibility and useful details |
| --- | --- |
| [pom.xml](pom.xml) | Module Maven descriptor: coordinates, dependencies/scopes, and any build overrides. |
