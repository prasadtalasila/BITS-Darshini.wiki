### Topic Outline ###

**Unit Tests**

* Spring Java configuration for each unit test
    * classes with nested and autowired fields
* Mocks inside the Java configuration
* sample unit test class outline
* proper package structure for configuration


**Integration Tests**

* Autowiring of WebApp Context

---

###  Directory Structure ###
All the unit tests written for BITS-Darshini are placed in the directory :
>[BITS-Darshini/src/test/java/unit/](https://github.com/prasadtalasila/BITS-Darshini/tree/dev/src/test/java/unit)

Whereas all the integration tests are in the directory : 
>[BITS-Darshini/src/test/java/integration/](https://github.com/prasadtalasila/BITS-Darshini/tree/dev/src/test/java/integration)

### Naming Convention ###
The package in which a test is placed follows the following convention in the src/test/java directory:

>{type of test(unit/integration)}.{package structure of class to be tested}

for example, to write the unit test for a class in package **in.ac.bits.protocolanalyzer.analyzer**,
we name the test package
    
 **unit.in.ac.bits.protocolanalyzer.analyzer**


## Spring testing Guidelines ##
### Annotations ###
Note that each test class is annotated with :

    @RunWith(SpringJUnit4ClassRunner.class)
which indicates that the class should use Spring's JUnit facilities 

And also : 

    @ContextConfiguration(classes = XYZConfig.class, loader = AnnotationConfigContextLoader.class)
which indicates the the class to be tested.

[Sample Unit test](https://github.com/prasadtalasila/BITS-Darshini/blob/dev/src/test/java/unit/in/ac/bits/protocolanalyzer/analyzer/PerformanceMetricsTest.java)

### Configuration Classes ###
Config classes enable us to centralize all the configuration and autowire beans in test class.

They are annotated with **@Configuration** annotation.
The config file for the above sample test is placed in package :
>unit.config.in.ac.bits.protocolanalyzer.analyzer (only change being addition of ".config" after unit) 

[Sample Config class](https://github.com/prasadtalasila/BITS-Darshini/blob/dev/src/test/java/unit/config/in/ac/bits/protocolanalyzer/analyzer/PerformanceMetricsConfig.java)



## Integration Tests ##

For integration test, we need to autowire "WebApplicationContext" and annotate the class with @WebAppConfiguration in order for spring to know the presence of integration tests.

[Sample integration test](https://github.com/prasadtalasila/BITS-Darshini/blob/dev/src/test/java/integration/in/ac/bits/protocolanalyzer/mvc/model/ExperimentTest.java)


## Helpful Links ##

Below are some concise resources from which a great insight on spring testing can be gained :

1. [Integration Testing in Spring](http://www.baeldung.com/integration-testing-in-spring)
1. [Unit Testing in Spring](https://docs.spring.io/spring-batch/trunk/reference/html/testing.html)


