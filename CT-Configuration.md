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

[Notice how beans - ElasticSearchConfig and esFactoryImpl - are defined inside the class, and then are used as autowire elasticSearchConfig field in [ElasticSearchConfigTest.java](https://github.com/prasadtalasila/BITS-Darshini/blob/c7c8f501e92b5a0f2bb24dbc50e64d72228f48e9/src/test/java/unit/in/ac/bits/protocolanalyzer/persistence/repository/ElasticSearchConfigTest.java#L31).                                                                      
Also, notice that there are two bean definitions (ElasticSearchConfig and esFactoryImpl) inside ElasticSearchConfigTestConfig.java, but only one autowired field (elasticSearchConfig) in [ElasticSearchConfigTest.java](https://github.com/prasadtalasila/BITS-Darshini/blob/c7c8f501e92b5a0f2bb24dbc50e64d72228f48e9/src/test/java/unit/in/ac/bits/protocolanalyzer/persistence/repository/ElasticSearchConfigTest.java). The other definition (esFactoryImpl) is needed because it is a dependency of [ElasticSearchConfig.java](https://github.com/prasadtalasila/BITS-Darshini/blob/c7c8f501e92b5a0f2bb24dbc50e64d72228f48e9/src/main/java/in/ac/bits/protocolanalyzer/persistence/repository/ElasticSearchConfig.java#L20) in form of an autowired field.]

#### References
1. Using nested imports of configuration - [boraji](https://www.boraji.com/spring-4-import-and-importresource-example), [Tobias Flohre](https://blog.codecentric.de/en/2012/07/spring-dependency-injection-styles-why-i-love-java-based-configuration/)
