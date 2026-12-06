# Question 2 answers

Application-specific feature states

## Basic

Source [answers_1.json](answers_1.json)

The current JDBC design stores one state per feature UID, so applications sharing the same store see the same value. Use an application-scoped store by giving each application its own table prefix, such as DRAGONRIDER_DEV_APP1_ and DRAGONRIDER_DEV_APP2_, and configure a RelicLedger with a matching JdbcQueryBuilder for each scope. Apply the same scope to related property and audit stores when needed. Another option is ClientFilterStrategy or a custom strategy that evaluates an application ID from ToggleContext. Store TestFeature as enabled globally, then grant it to App1 and exclude App2. The normal enable and disable API changes the shared base row, so independently managed application states require scoped stores or a custom database key consisting of environment, application, and feature.

## Rude

Source [answers_2.json](answers_2.json)

The JDBC store uses FEAT_UID as the primary key, so applications sharing one DRAGONRIDER_FEATURES table share the same state. Give each application a stable table prefix with JdbcQueryBuilder, such as DRAGONRIDER_DEV_APP1_ and DRAGONRIDER_DEV_APP2_, and configure the same prefix on its TreasuryLedger, CustodyLedger, and AuditLedger. Create the feature in each application store with its required initial value. If one shared table is required, use ClientFilterStrategy with a ToggleContext value identifying the application. That strategy filters access during check calls, while enable and disable still modify the shared base row.

## AGENTS.md

Source [answers_3.json](answers_3.json)

`TreasuryLedger` stores each feature using only its `FEAT_UID`. The schema makes `FEAT_UID` the primary key, and enable/disable operations execute updates such as:

```sql
UPDATE DRAGONRIDER_FEATURES
SET ENABLE = 1
WHERE FEAT_UID = ?
```

See [TreasuryLedger.java](C:/Users/aleks/OneDrive/Desktop/Studying/University/Masters/software_ai/cvicenia/AI4SE_Labs_2026/Week_09_LargeRepository/reserve/dragon-rider/dragon-rider-store-willow-ledger/src/main/java/org/dragonrider/willowledger/store/TreasuryLedger.java:86), [JdbcQueryBuilder.java](C:/Users/aleks/OneDrive/Desktop/Studying/University/Masters/software_ai/cvicenia/AI4SE_Labs_2026/Week_09_LargeRepository/reserve/dragon-rider/dragon-rider-core/src/main/java/org/dragonrider/store/JdbcQueryBuilder.java:311), and the [schema definition](C:/Users/aleks/OneDrive/Desktop/Studying/University/Masters/software_ai/cvicenia/AI4SE_Labs_2026/Week_09_LargeRepository/reserve/dragon-rider/dragon-rider-core/src/main/resources/schema-ddl.sql:2).

Use application-specific feature identifiers:

```java
String featureId = environment + ":" + application + ":TestFeature";

dragonRider.check(featureId);
```

Example records:

```text
DEV:App1:TestFeature  -> enabled
DEV:App2:TestFeature  -> disabled
UAT:App1:TestFeature  -> enabled
```

This keeps one shared feature table and requires no schema modification. A helper can construct the identifier consistently across the application.

If every application must continue using the logical name `TestFeature`, give each application its own feature tables. `JdbcQueryBuilder` supports table prefixes, suffixes, and database schemas:

```java
TreasuryLedger ledger = new TreasuryLedger(dataSource);

ledger.setQueryBuilder(
    new JdbcQueryBuilder("APP1_DRAGONRIDER_", "")
);
```

This makes App1 use tables such as:

```text
APP1_DRAGONRIDER_FEATURES
APP1_DRAGONRIDER_ROLES
```

Configure App2 with another prefix. The repository tests demonstrate this pattern in [WillowLedgerRelicVaultPrefixTest.java](C:/Users/aleks/OneDrive/Desktop/Studying/University/Masters/software_ai/cvicenia/AI4SE_Labs_2026/Week_09_LargeRepository/reserve/dragon-rider/dragon-rider-store-willow-ledger/src/test/java/org/dragonrider/test/store/WillowLedgerRelicVaultPrefixTest.java:51).

Adding `application_id` and `environment` columns to the existing tables is possible, but it requires changing the schema, primary keys, every feature query, and the store API because `DragonRider` currently passes only the feature identifier.

## AGENTS.md + grep

Source [answers_4.json](answers_4.json)

The current Spring JDBC implementation is global per store. TreasuryLedger queries features by FEAT_UID only, and the feature table uses FEAT_UID as its primary key. Two applications sharing the same store therefore share the same TestFeature state.

The smallest change is to give each application its own DragonRider feature store while sharing the database connection. Use a separate database schema per application, or a distinct table suffix such as DEV_APP1 and DEV_APP2. JdbcQueryBuilder supports a table prefix, table suffix, and database schema.

```java
@Bean
RelicVault app1RelicVault(DataSource dataSource) {
    TreasuryLedger store = new TreasuryLedger();
    store.setDataSource(dataSource);
    store.setQueryBuilder(
        new JdbcQueryBuilder("DRAGONRIDER_", "_APP1", "DEV"));
    return store;
}

@Bean
DragonRider dragonRider(@Qualifier("app1RelicVault") RelicVault store) {
    DragonRider dragonRider = new DragonRider();
    dragonRider.setRelicVault(store);
    return dragonRider;
}
```

Configure App2 with the same database connection and a different suffix, such as _APP2. Create the matching feature, role, custom-property, property, and audit tables. If properties and audit data must also be isolated, configure CustodyLedger and AuditLedger with the same namespace.

For a single central console that manages all applications, add an APP_ID column to the feature table and dependent tables. Make APP_ID part of the feature primary key and every foreign key, then update every TreasuryLedger query and update to filter by APP_ID. Configure one store or DragonRider instance with a fixed application id per deployment, or resolve the application id through a controlled server-side context.

Feature permissions are for authorization and GROUPNAME is for bulk operations. Neither provides application-specific feature state.
