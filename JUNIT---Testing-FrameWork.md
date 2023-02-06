
### JUNIT 4


What is Junit ?

Junit is a unit testing framework used to write the test the java codes.

 ## **Features**

1. Provides assertion  API to compare the expected and actual data.

1. Provides test fixtures to reuse the code for multiple tests.

1. provides suite to run the multiple test-cases from different classes at a time.

## **Sample Code**

public class SampleTest {

    @Test
    public void testSample() {

        Sample s = new Sample();
        assertEquals("Franklin", s.getName());
    }}


## Fixtures

1. As a name suggest, Fixture is a fixed state of a set of objects used  as a baseline for running tests.

## Examples of Fixtures,

1. Preparation of input data and setup/creation of fake or mock objects.

2. Loading a database with a specific known set of data.


Annotations used to setup fixtures

**@Before** - The method annotate with this annotation will run before every testcase of this class. we can use this method setup/initialize object

**@After** - The method annotate with this annotation will run after every testcase of this class.we can use this method to teardown/clear the data after completion test case.

**@BeforeClass** - The method annotate with this annotation will run only once for this class and it runs  before all the testcases are started.

**@AfterClass** - The method annotate with this annotation will run only once for this class and it runs  after all testcases are completed.

## Fixtures Sample code :

import org.junit.*;
import static org.junit.Assert.*;
import java.util.*;
 
`public class SimpleTest {`
 
    `private Collection collection;`
    
    `@BeforeClass`
    `public static void oneTimeSetUp() {`
        `// one-time initialization code        `
    `}`
 
    `@AfterClass`
    `public static void oneTimeTearDown() {`
        `// one-time cleanup code`
    `}`
 
    `@Before`
    `public void setUp() {`
        `collection = new ArrayList();`
    `}`
    
    `@After`
    `public void tearDown() {`
        `collection.clear();`
    `}`
 
    `@Test`
    `public void testEmptyCollection() {`
        `assertTrue(collection.isEmpty());`
    `}`
    
    `@Test`
    `public void testOneItemCollection() {`
        `collection.add("itemA");`
        `assertEquals(1, collection.size());`
    `}`
`}`

**Method Execution Order**

* oneTimeSetUp()
* setUp()
* testEmptyCollection()
* tearDown()
* setUp()
* testOneItemCollection()
* tearDown()
* oneTimeTearDown()

## Frequently used Annotations

**@Before** - The method annotate with this annotation will run before every testcase of this class. we can use this method setup/initialize object

**@After** - The method annotate with this annotation will run after every testcase of this class.we can use this method to teardown/clear the data after completion test case.

**@BeforeClass** - The method annotate with this annotation will run only once for this class and it runs  before all the testcases are started.

**@AfterClass** - The method annotate with this annotation will run only once for this class and it runs  after all testcases are completed.

**@Test** - It is a method level annotation used to indicate/state that it is a test case. In Previous versions, we create a method starts with **test** to state that it is a test case.

**@Ignore** -It is just to ignore the testcase from running. Eg: not implemented fully, but written testcases or due to some failures,if the test case is failing .then use this annotation to ignore that case.But anyway It'll consider as a test and it's reported as Ignored test case.

**@Test(timeout = 500)** - This timeout paramater used with test annotation is just to ensure that our test case able to complete within the given time. This really helps, if we have a SLA agreement for the service. The configured time is in millisecond.

**@Test(expected = IllegalArgumentException.class)** -This expected parameter is used to check,our service /method throws the right exception or not.



## ASSERTIONS 

1. Assertions APIs are used to ensure that the **actual and expected** data is same or not or used to compare the actual and expected result.

1. Junit provides  the assertions for all **primitive types, Objects, and arrays** (either of primitives or Objects).

Frequently used Assertions

* AssertEquals

* assertArrayEquals

* assertNotNull

* assertNull

* assertNotSame

* assertSame

* assertTrue

* assertFalse

* assertThat

* fail - The fail assertion used to fails a test  by throwing an AssertionFailedError. 

 when we want to make a test failing during its development. use this  fail API.

eg :  In the below method , It can be used to verify that an actual exception is thrown or not

If it throws ,it goes to catch block. else fail the tetcase by using the **fail** api

    @Test
    public void whenCheckingExceptionMessage_thenEqual() {

        try {
            methodThatShouldThrowException();
            fail("Exception not thrown");
        }
        catch (UnsupportedOperationException e) {
            assertEquals("Operation Not Supported", e.getMessage());
        }
    }


## Test Execution Order


* By default, JUnit executes tests in any order.

* To change the test execution order simply annotate your test class using **@FixMethodOrder** and specify one of the available MethodSorters:

* It is a class Level Annotation.

Eg:

**@FixMethodOrder(MethodSorters.JVM)**  - Leave the method to any order by the JVM.

**@FixMethodOrder(MethodSorters.NAME_ASCENDING)** - Sorts the test Methods by Method name, in lexicographic order.


## Aggregating Tests in Suites

To run multiple test cases from different test classes  in a same time. Then Make it as suite and run it.

To create a suite in junit 4

Just create a class ie(suite class eq:TestSuite.class) and annotate it with 

@RunWith(Suite.class),

then annotate it with @SuiteClassess({
//add the classes, we want to run it as suite
 eg:` LoginTest.class,`
     `UserTest.class`
`})`

## Exception Testing

In some cases, We have to verify that the code throws right exception or not.

To check that, 3 options are available

1. Expected Exceptions `(@Test(expected = IndexOutofBoundException.class))`

1. use try/catch 

1. ExpectedException Rule


**use try/catch** 
In expected parameter of test,We can only validate what type of exception it throws.We can't validate the error Message, To do that, we use try/catch

  `@Test`
    `public void testExceptionMessage() {`

        `try {`
            `new ArrayList<Object>().get(0);`
            `fail("Expected an IndexOutOfBoundsException to be thrown");`
        `}`
        `catch (IndexOutOfBoundsException anIndexOutOfBoundsException) {`
            `assertThat(anIndexOutOfBoundsException.getMessage(), is("Index: 0, Size: 0"));`
        `}`
    `}`

The above method throws exception, and also we can validate the message in catch block.

3. **Expected Exception Rule**

As the name suggests, we can use the **ExpectedException** rule to verify that some code throws an expected exception.

`@Rule`
    `public final ExpectedException thrown = ExpectedException.none();`


    `@Test`
    `public void givenIllegalArgument_whenExceptionThrown_MessageAndCauseMatches() {`

        `thrown.expect(IllegalArgumentException.class);`
        `thrown.expectCause(isA(NullPointerException.class));`
        `thrown.expectMessage("This is illegal");`

        `throw new IllegalArgumentException("This is illegal", new NullPointerException());`
    `}`




## Rule

JUnit provides a number of useful predefined rules as part of the library. We can find all these rules in the **org.junit.rules package.**

The field annotate with @rule will create and delete the rule for each test case. eg:
* Using the TemporaryFolder rule, we can manage the creation of files and folders that should be deleted when the test method terminates


So how can we use rules? We can use JUnit 4 rules by following these simple steps:

* Add a public field to our test class and ensure that the type of this field is a subtype of the org.junit.rules.TestRule interface

* Annotate the field with the @Rule annotation

For Eg, refer the expectedException rule code.

To know more about [rules](https://www.baeldung.com/junit-4-rules)



