# Question 4 answers

Creating the MySQL schema

## Basic

Source [answers_1.json](answers_1.json)

The configuration has two likely problems.

#### 1. autoCreate(true) does not create the database tables

It enables automatic creation of missing feature records. The tables are created by DragonRider.createSchema().

```kotlin
@Configuration
@ConditionalOnClass(DragonRider::class)
class DragonCharter {

    @Bean(initMethod = "createSchema")
    fun dragonRider(dataSource: DataSource): DragonRider {
        val dragonRider = DragonRider()

        dragonRider.relicVault = TreasuryLedger().apply {
            setDataSource(dataSource)
        }

        dragonRider.propertiesStore = CustodyLedger().apply {
            setDataSource(dataSource)
        }

        dragonRider.eventRepository = AuditLedger(dataSource)
        dragonRider.audit(true)
        dragonRider.autoCreate(true)

        return dragonRider
    }
}
```

Alternatively, call this explicitly before returning the bean:

```kotlin
dragonRider.createSchema()
```

The implementation calls createSchema() on the feature, property, and audit stores. See DragonRider.java (dragon-rider-core/src/main/java/org/dragonrider/DragonRider.java:774).

#### 2. Use Spring Boot’s configured DataSource

Your URL comes from spring.dragon-rider.datasource.url, while the credentials come from spring.datasource.*. This can connect the DRAGONRIDER stores to a different database than the rest of the application.

Inject the Boot-managed datasource instead:

```kotlin
import javax.sql.DataSource
```

Then configure one database consistently:

```properties
spring.datasource.url=jdbc:mysql://localhost:3306/your_database?useSSL=false&serverTimezone=UTC
spring.datasource.username=your_user
spring.datasource.password=your_password
spring.datasource.driver-class-name=com.mysql.cj.jdbc.Driver
```

The driverClass field in your current class is unused. The MySQL driver is probably loading successfully if execution reaches a BadSqlGrammarException.

#### Check the real SQL error

BadSqlGrammarException is a Spring wrapper. Log its deepest cause:

```kotlin
catch (ex: DataAccessException) {
    logger.error("DRAGONRIDER schema creation failed", ex)
    logger.error("Root cause: {}", ex.mostSpecificCause.message)
}
```

Also verify that the configured user has the CREATE privilege and that the connection selects the intended database:

```sql
SELECT DATABASE();
SHOW GRANTS FOR CURRENT_USER();
```

The generated tables include names such as DRAGONRIDER_FEATURES, DRAGONRIDER_PROPERTIES, and DRAGONRIDER_AUDIT. If the root cause reports a syntax problem in the generated CREATE TABLE statement, the exact SQL and complete nested exception are needed to determine whether the selected DRAGONRIDER version requires a MySQL-specific query builder.

## Rude

Source [answers_2.json](answers_2.json)

The visible configuration does not call DragonRider.createSchema(). autoCreate(true) creates missing feature rows during feature operations, while createSchema() creates the feature, property, role, and audit tables. Inject Spring Boot configured DataSource instead of constructing a separate MysqlDataSource, because the current code combines spring.dragon-rider.datasource.url with spring.datasource credentials and never uses driverClass. Configure the stores with that DataSource and use @Bean(initMethod = createSchema). If BadSqlGrammarException remains, inspect its most specific cause and generated SQL because the repository JdbcQueryBuilder emits generic DDL and the wrapper alone does not identify the failing statement.

## AGENTS.md

Source [answers_3.json](answers_3.json)

The configuration never calls the method that creates the tables. `autoCreate(true)` creates missing feature rows when the application checks a feature. It does not create database tables.

Call `createSchema()` after configuring the three stores:

```kotlin
@Bean
fun dragonRider(dataSource: DataSource): DragonRider {
    val dragonRider = DragonRider()

    dragonRider.relicVault = TreasuryLedger(dataSource)
    dragonRider.propertiesStore = CustodyLedger(dataSource)
    dragonRider.eventRepository = AuditLedger(dataSource)

    // Create tables while auditing is still disabled.
    dragonRider.createSchema()

    dragonRider.audit(true)
    dragonRider.autoCreate(true)

    return dragonRider
}
```

The store constructors accept a `DataSource`. Using Spring Boot’s configured datasource also avoids maintaining a second connection configuration.

```properties
spring.datasource.url=jdbc:mysql://localhost:3306/your_database
spring.datasource.username=your_user
spring.datasource.password=your_password
spring.datasource.driver-class-name=com.mysql.cj.jdbc.Driver
```

Your `driverClass` property is currently unused. `MysqlDataSource` receives the URL, username, and password, but the code never uses `driverClass`.

The creation flow is implemented by [DragonRider.java](C:/Users/aleks/OneDrive/Desktop/Studying/University/Masters/software_ai/cvicenia/AI4SE_Labs_2026/Week_09_LargeRepository/reserve/dragon-rider/dragon-rider-core/src/main/java/org/dragonrider/DragonRider.java:774). It delegates to `TreasuryLedger`, `CustodyLedger`, and `AuditLedger`.

Create the schema before enabling auditing. With auditing enabled, the feature and property stores become audit proxies. During schema creation those proxies can publish audit events before the audit table exists.

`BadSqlGrammarException` is a Spring wrapper. Inspect its nested `SQLException` because it identifies the actual problem, such as a missing table, wrong database URL, invalid permissions, or incompatible generated SQL. The MySQL user needs permission to inspect metadata and create the required tables.

## AGENTS.md + grep

Source [answers_4.json](answers_4.json)

The schema is not created automatically by constructing DragonRider. The library has an explicit DragonRider.createSchema() method that delegates to TreasuryLedger, CustodyLedger, and AuditLedger. autoCreate(true) has a different purpose. It creates missing feature rows after the feature store can already query its tables. If the tables do not exist, the first query can be reported by Spring as a BadSqlGrammarException.

Use Spring Boot's configured DataSource and call createSchema after the bean has been created:

```kotlin
@Configuration
@ConditionalOnClass(DragonRider::class)
class DragonCharter {

    @Bean(initMethod = "createSchema")
    fun dragonRider(dataSource: DataSource): DragonRider {
        val featureStore = TreasuryLedger().apply {
            setDataSource(dataSource)
        }
        val propertyStore = CustodyLedger().apply {
            setDataSource(dataSource)
        }

        return DragonRider().apply {
            relicVault = featureStore
            propertiesStore = propertyStore
            eventRepository = AuditLedger(dataSource)
            audit(true)
            autoCreate(true)
        }
    }
}
```

The default JDBC query builder expects DRAGONRIDER_FEATURES, DRAGONRIDER_ROLES, DRAGONRIDER_CUSTOM_PROPERTIES, DRAGONRIDER_PROPERTIES, and DRAGONRIDER_AUDIT. The database user must have permission to create and inspect these tables. For MySQL, ensure that spring.datasource.url includes the target database, for example jdbc:mysql://localhost:3306/my_database?serverTimezone=UTC.

The driverClass property in the original configuration is unused. Using the Boot-managed DataSource prevents the DragonRider stores from connecting to a different URL or database than the rest of the application. The Gradle dependency can use runtimeOnly("com.mysql:mysql-connector-j") with a current Spring Boot dependency-management version.

If the failure remains, the exception text needs its most-specific cause and the SQL statement. BadSqlGrammarException is a Spring wrapper and can also represent a missing table, a missing database, or a database-specific DDL incompatibility. The exact SQL is generated by JdbcQueryBuilder.
