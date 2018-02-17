In Spring, you can use `@PropertySource` annotation to externalize your configuration to a properties file.
The `@PropertySource` annotation is used to add any source of key-value pairs to spring’s Environment.   The Environment object represents the spring environment in which the current application is running.

#### Example : 
1. [ElasticSearchConfig.java](https://github.com/prasadtalasila/BITS-Darshini/blob/c7c8f501e92b5a0f2bb24dbc50e64d72228f48e9/src/main/java/in/ac/bits/protocolanalyzer/persistence/repository/ElasticSearchConfig.java#L17)

[The class mentioned above uses `@PropertySource` to autowire an Environment field, which it then passes to [ElasticSearchFactoryImpl.java](https://github.com/prasadtalasila/BITS-Darshini/blob/c7c8f501e92b5a0f2bb24dbc50e64d72228f48e9/src/main/java/in/ac/bits/protocolanalyzer/persistence/repository/ElasticSearchFactoryImpl.java#L13). This class extracts the values corresponding to specific keys from a file specified.]


#### Resources : 
1. http://www.baeldung.com/properties-with-spring
2. https://www.mkyong.com/spring/spring-propertysources-example/