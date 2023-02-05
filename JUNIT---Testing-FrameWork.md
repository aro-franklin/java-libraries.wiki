What is Junit ?

Junit is a unit testing framework used to write the test the java codes.

 ## **Features**

1. Provides assertion  API to compare the expected and actual data.

1. Provides test fixtures to reuse the code for multiple tests.

1. provides suite to run the multiple test-cases from different classes at a time.

## **Sample Code**

`public class SampleTest{`

`@Test`
`public void testSample()`
`{`
    `Sample s =new Sample();`
`assertEquals("Franklin", s.getName());`

`}`

`}`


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

## Execution order 
***

* oneTimeSetUp()
* setUp()
* testEmptyCollection()
* tearDown()
* setUp()
* testOneItemCollection()
* tearDown()
* oneTimeTearDown()

## Frequently used Annotations













