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

**@Ignore **-It is just to ignore the testcase from running. Eg: not implemented fully, but written testcases or due to some failures,if the test case is failing .then use this annotation to ignore that case.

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


 By default, JUnit executes tests in any order.

To change the test execution order simply annotate your test class using **@FixMethodOrder** and specify one of the available MethodSorters:






