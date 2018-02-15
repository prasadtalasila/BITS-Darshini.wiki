## Spring Configuration
`@Configuration`

This annotation is used on classes that define beans. @Configuration is an analog for an XML configuration file – it is configuration using Java classes. A Java class annotated with @Configuration is a configuration by itself and will have methods to instantiate and configure the dependencies.
Example :

    @Configuration
    public class HelloWorldConfig {
       @Bean 
       public HelloWorld helloWorld(){
          return new HelloWorld();
       }
    }

Examples of `Configuration` class in Darshini are given below :
1. [ElasticSearchConfigTestConfig.java](https://github.com/prasadtalasila/BITS-Darshini/blob/dev/src/test/java/unit/config/in/ac/bits/protocolanalyzer/persistence/repository/ElasticSearchConfigTestConfig.java)  

#### References
1. Using nested imports of configuration - [boraji](https://www.boraji.com/spring-4-import-and-importresource-example), [Tobias Flohre](https://blog.codecentric.de/en/2012/07/spring-dependency-injection-styles-why-i-love-java-based-configuration/)
