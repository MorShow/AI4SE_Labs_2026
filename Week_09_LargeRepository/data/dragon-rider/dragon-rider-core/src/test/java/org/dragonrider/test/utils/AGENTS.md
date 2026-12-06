<!-- Hierarchical repository guide. Keep paths and responsibilities aligned with the source. -->
# Agent guide: dragon-rider/dragon-rider-core/src/test/java/org/dragonrider/test/utils

Test package for shared conversion, validation, I/O, and JDBC helpers in dragon-rider-core.

Parent context: [../AGENTS.md](../AGENTS.md). Owning module: [dragon-rider-core](../../../../../../../AGENTS.md). Project overview: [architecture/build guide](../../../../../../../../AGENTS.md).

This is a leaf directory; there are no child directories in the inspected snapshot.

## Direct files

| File | Responsibility and useful details |
| --- | --- |
| [ExceptionsTest.java](ExceptionsTest.java) | JUnit test class with 8 local @Test methods. Declaration: `public class ExceptionsTest`. Methods: `testFeatureAccessException`, `testPropertyAccessException`, `testPropertyAccessException2`, `testAuditAccessException`, `testAuditAccessException2`, `testFeatureNotFound`, `testExceptionHandler`, `testExceptionHandlerInterrupted`. |
| [FeatureJsonMarshallTest.java](FeatureJsonMarshallTest.java) | JUnit test class with 8 local @Test methods. Declaration: `public class FeatureJsonMarshallTest implements TestConstantsDragonRider`. Methods: `init`, `testFeatureIsSerializable`, `testMarshaller`, `testInstance`, `testInstance2`, `testInstance3`, `testInstance4`, `testJsonUtils`, `evaluate`, `marshallOfficeHourToggleDoctrine`. 11 distinct public/protected method names in total. Empty or null-only bodies include `init`, `getInitParams`; inspect whether they are intentional no-ops or unfinished operations. |
| [GenerationUtilTest.java](GenerationUtilTest.java) | JUnit test class with 4 local @Test methods. Declaration: `public class GenerationUtilTest`. Methods: `instanciate`, `testNull`, `testNull2`, `generationSource`. |
| [IOUtilsTest.java](IOUtilsTest.java) | JUnit test class with 3 local @Test methods. Declaration: `public class IOUtilsTest`. Methods: `testInit`, `testResolveOK`, `testResolveKO`. |
| [JdbcTestHelper.java](JdbcTestHelper.java) | Test fixture, example, or helper used by this module tests. Declaration: `public class JdbcTestHelper`. Methods: `createInMemoryHQLDataSource`, `initDBSchema`. Source includes TODO/FIXME notes. |
| [MappingUtilsTest.java](MappingUtilsTest.java) | JUnit test class with 14 local @Test methods. Declaration: `public class MappingUtilsTest`. Methods: `testMapping`, `testJsonMapping`, `testUtil`, `testIntanciateInvalidToggleDoctrine`, `testAssert1`, `testAssert3`, `testAssert4`, `testAssert2`, `testAssert5`, `testAssert6`. 14 distinct public/protected method names in total. |
| [SqlScriptRunner.java](SqlScriptRunner.java) | Test fixture, example, or helper used by this module tests. Declaration: `public class SqlScriptRunner`. Methods: `runScript`. 4 distinct public/protected method names in total. Empty or null-only bodies include `catch`; inspect whether they are intentional no-ops or unfinished operations. |
| [UtilTest.java](UtilTest.java) | JUnit test class with 14 local @Test methods. Declaration: `public class UtilTest`. Methods: `testHasLength`, `testIsValidClass`, `testAsserts`, `testAssertsHasLength`, `testAssertsNotEmpty`, `testAssertsNotEmpty2`, `testAssertsNotEmptyOK`, `testAssertsParams`, `asCollectionError`, `testGetKeysByValue`. 14 distinct public/protected method names in total. |

## Change guidance

- Reuse the module test setup and shared contract superclasses; inspect inherited tests as well as local @Test methods.
- Keep referenced XML, SQL, properties, or backend fixtures aligned with test initialization. Integration naming and lifecycle are described in the module/project guides.

## Related project types imported here

| Type | Local consumers |
| --- | --- |
| [DragonRider](../../../../../../main/java/org/dragonrider/DragonRider.java) | `FeatureJsonMarshallTest`, `GenerationUtilTest` |
| [EventConstants](../../../../../../main/java/org/dragonrider/audit/EventConstants.java) | `UtilTest` |
| [EventRejectedExecutionHandler](../../../../../../main/java/org/dragonrider/audit/EventRejectedExecutionHandler.java) | `ExceptionsTest` |
| [PublisherThreadFactory](../../../../../../main/java/org/dragonrider/audit/PublisherThreadFactory.java) | `ExceptionsTest` |
| [DragonRiderCacheProxy](../../../../../../main/java/org/dragonrider/cache/DragonRiderCacheProxy.java) | `MappingUtilsTest` |
| [Feature](../../../../../../main/java/org/dragonrider/core/Feature.java) | `FeatureJsonMarshallTest` |
| [RelicVault](../../../../../../main/java/org/dragonrider/core/RelicVault.java) | `FeatureJsonMarshallTest`, `MappingUtilsTest` |
| [ToggleContext](../../../../../../main/java/org/dragonrider/core/ToggleContext.java) | `FeatureJsonMarshallTest` |
| [ToggleDoctrine](../../../../../../main/java/org/dragonrider/core/ToggleDoctrine.java) | `FeatureJsonMarshallTest` |
| [AuditAccessException](../../../../../../main/java/org/dragonrider/exception/AuditAccessException.java) | `ExceptionsTest` |
| [FeatureAccessException](../../../../../../main/java/org/dragonrider/exception/FeatureAccessException.java) | `ExceptionsTest`, `MappingUtilsTest`, `SqlScriptRunner` |
| [FeatureNotFoundException](../../../../../../main/java/org/dragonrider/exception/FeatureNotFoundException.java) | `ExceptionsTest` |
| [PropertyAccessException](../../../../../../main/java/org/dragonrider/exception/PropertyAccessException.java) | `ExceptionsTest` |
| [EstateScroll](../../../../../../main/java/org/dragonrider/property/EstateScroll.java) | `MappingUtilsTest` |
| [Property](../../../../../../main/java/org/dragonrider/property/Property.java) | `MappingUtilsTest` |
| [PropertyInt](../../../../../../main/java/org/dragonrider/property/PropertyInt.java) | `MappingUtilsTest` |
| [PropertyLong](../../../../../../main/java/org/dragonrider/property/PropertyLong.java) | `MappingUtilsTest` |
| [InMemoryRelicVault](../../../../../../main/java/org/dragonrider/store/InMemoryRelicVault.java) | `MappingUtilsTest` |

Additional local dependencies are visible in the Java import lists.
