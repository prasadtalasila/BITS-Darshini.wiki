Welcome to the PacketAnalyzer wiki!

This page serves as a landing page for the wiki and provides information about how to build and deploy the application. For more information about the components of this application, please check other wiki pages.

# Build

This is a Maven application and hence can be built with maven.

## Command line

From the root directory of the application (where pom.xml file is present) type the following command in your terminal - 

``` bash 
mvn package
```

For the very first time, it can take a few minutes where it has to download the transitive cover of the dependencies mentioned in pom.xml file.

You can even make a clean build in subsequent times by following command - 
```bash
mvn clean package
```

Make sure you have [Maven-clean plugin](https://maven.apache.org/plugins/maven-clean-plugin/) installed.

## IDE Plugins

If you are using any IDE like Eclipse then make sure you have the Maven Plugin installed (e.g. [Eclipse-Maven-Plugin](http://www.eclipse.org/m2e/)).

# Deploy