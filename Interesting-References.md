
### for Analyzer Cell ###
[jnetpcap in closure](https://github.com/ruedigergad/clj-net-pcap)    
http://medici.pnl.gov/ (framework for data intensive analysis)   
Pipeline used in ESB (https://developer.mulesoft.com/)      
http://p4.org/ (language for specifying the parser configurations)   
https://github.com/p4lang   
[Java Plugin Framework](http://jpf.sourceforge.net/)    
[rich text editor](https://quilljs.com/)    
Quartz - Java job scheduler [website](http://www.quartz-scheduler.org/), [github](https://github.com/quartz-scheduler/quartz), [alternatives](https://java-source.net/open-source/job-schedulers)    

See Spring Integration framework

* http://projects.spring.io/spring-integration/   
* https://github.com/spring-projects/spring-integration/tree/master/spring-integration-ip/src/main/java/org/springframework/integration/ip/tcp/serializer   
* [Spring flo](https://docs.pivotal.io/spring-flo/)    
* [Spring Cloud Dataflow](http://cloud.spring.io/spring-cloud-dataflow/)    
* [Spring Plugin Framework](https://github.com/spring-projects/spring-plugin) - a light weight alternative to OSGi system.    
* [Spring Component Scan](https://dzone.com/articles/spring-component-scan) - load spring  components from different directories.
* [Spring technical Terms](https://springframework.guru/spring-framework-annotations/)
* [Spring core tutorials by boraji](https://www.boraji.com/category/spring-core)

### Google Guice ###
[Comparison with Spring](http://www.theserverside.com/feature/Spring-vs-Guice-The-Clash-of-the-IOC-Containers)    
[Github home page](https://github.com/google/guice)    


### Security ###
Elastic Search security - [review](https://sematext.com/blog/2017/01/18/elasticsearch-security-authentication-encryption-backup/?utm_medium=social&utm_source=Quora&utm_campaign=elasticsearch-security&utm_content=blog), [search guard](https://github.com/floragunncom/search-guard), [security plug-ins](https://www.elastic.co/guide/en/elasticsearch/plugins/current/security.html)    
[X-Pack](https://www.elastic.co/products/x-pack/security) - a security plug-in for ELK stack (paid version), [docs](https://www.elastic.co/guide/en/x-pack/current/xpack-introduction.html)     
[SearchGuard](https://github.com/floragunncom/search-guard) - open source equivalent to X-Pack    
[crypto-js](https://github.com/brix/crypto-js) - javascript library of crypto standards    
[node-sodium](https://github.com/paixaop/node-sodium), [libsodium](https://github.com/jedisct1/libsodium.js) - nodejs wrappers for NaCl library    
[libsodium](https://www.gitbook.com/book/jedisct1/libsodium/details) - updated implmentation of NaCl.    
libsodium - [doc](https://download.libsodium.org/doc/)    
[Secure Remote Password](http://srp.stanford.edu/) - key negotiation from password, SRP6a is the latest version    
[RFC5054](https://tools.ietf.org/html/rfc5054) - Using the Secure Remote Password (SRP) Protocol for TLS Authentication    
Also see chapter 14 of Cyptography Engineering, Bruce Schneier et al., 2010.    
Stanford Javascript Crypto Library - [website](http://bitwiseshiftleft.github.io/sjcl/), [github](https://github.com/bitwiseshiftleft/sjcl), [paper](http://bitwiseshiftleft.github.io/sjcl/acsac.pdf)    
[GNU Crypto](http://www.gnu.org/software/gnu-crypto/) - A JAVA cryptographic library    
[Nimbus SRP](http://connect2id.com/products/nimbus-srp) - SRP implementation in Java and Javascript    
Recommended ciphers and configuration for popular web servers - [Cypher List](https://cipherli.st/), [SSL Labs](https://github.com/ssllabs/research/wiki/SSL-and-TLS-Deployment-Best-Practices#23-use-secure-cipher-suites), [OWASP](https://www.owasp.org/index.php/Transport_Layer_Protection_Cheat_Sheet), [stackoverflow](http://security.stackexchange.com/questions/76993/now-that-it-is-2015-what-ssl-tls-cipher-suites-should-be-used-in-a-high-securit), [Mozilla](https://wiki.mozilla.org/Security/Server_Side_TLS#Recommended_configurations)    
Use [Spring Security Framework](http://projects.spring.io/spring-security/) for security needs    
https://dzone.com/articles/simple-attribute-based-access-control-with-spring    
http://www.ai-lab.it/armando/pub/ABACAPI.pdf    


### REST API ###
Best is the [Jersey](https://jersey.java.net/); see Jersey doc - [1](https://docs.oracle.com/cd/E19776-01/820-4867/index.html), [2](http://www.vogella.com/tutorials/REST/article.html)    
REST frameworks in Java - [1](http://www.coolcoder.in/2015/02/6-powerful-frameworks-for-creating.html), [2](http://www.gajotres.net/best-available-java-restful-micro-frameworks/), [3](https://www.tutorialspoint.com/restful/index.htm)    
[Spark](http://sparkjava.com/)    

### Application Debugging / Profiling ###
flame graphs - [home page](http://www.brendangregg.com/flamegraphs.html), [github](https://github.com/brendangregg/FlameGraph), usage articles-[1](https://blog.codecentric.de/en/2017/09/jvm-fire-using-flame-graphs-analyse-performance/),[2](https://gist.github.com/kayousterhout/7008a8ebf2babeedc7ce6f8723fd1bf4),[3](http://psy-lob-saw.blogspot.in/2017/02/flamegraphs-intro-fire-for-everyone.html), [4]((http://blog.jerometerry.com/2016/12/generating-java-mixed-mode-flame-graphs.html)), [from Java flight recorder to flame graph](https://github.com/chrishantha/jfr-flame-graph),     
[Brief comparison](https://blog.idrsolutions.com/2014/06/java-performance-tuning-tools/)    
VisualVM - [1](https://visualvm.github.io/), [2](https://visualvm.java.net/gettingstarted.html)    
[satoris](https://www.autoletics.com/tools/satoris) - performance tuning tool    
[GCViewer](http://www.tagtraum.com/gcviewer.html)    
[Java Mission Control](http://www.oracle.com/technetwork/java/javaseproducts/mission-control/java-mission-control-1998576.html)    
JProbe - [review](http://www.javaperformancetuning.com/tools/jprobe/)    
see the free licenses for the open-source projects offered by [JProfiler](http://www.ej-technologies.com/products/jprofiler/overview.html), [Perfino](http://www.ej-technologies.com/products/perfino/overview.html)    
https://www.dynatrace.com/technologies/java-monitoring/tomcat/    
http://byteman.jboss.org/    
[Tomcat Performance Monitoring and Tuning]( https://dzone.com/articles/tomcat-performance-monitoring)    
http://tomcat.apache.org/tomcat-8.0-doc/monitoring.html    
[JAMon](http://jamonapi.sourceforge.net/)    
[JVM profiling tools](https://github.com/jvm-profiling-tools)    
[InTrace](http://mchr3k.github.io/org.intrace/) and [other tools](http://mchr3k.github.io/org.intrace/related.html)       
[statsd jvm profiler](https://github.com/etsy/statsd-jvm-profiler)    
[JVM garbage collection algorithms](http://blog.takipi.com/garbage-collectors-serial-vs-parallel-vs-cms-vs-the-g1-and-whats-new-in-java-8/?utm_source=blog&utm_medium=in-post&utm_content=java9top&utm_campaign=java)
Java Path Finder - [website](https://babelfish.arc.nasa.gov/trac/jpf/wiki)


### Elastic Search ###
[docker-elasticsearch](https://github.com/dockerfile/elasticsearch)

### Visualization ###
ELK Stack - [Logstash cookbook](https://github.com/lusis/chef-logstash), [tutorial](https://logz.io/learn/complete-guide-elk-stack/)   
[Grafana](https://grafana.com/) - useful for visualization of performance metrics, also called as Kibana for metrics    
[metrics](https://github.com/dropwizard/metrics) - A dropwizard (java) library for reporting metrics    
[Probes Open API](http://autoletics.github.io/probes-api/) - metering API    
[Kibana](https://www.elastic.co/products/kibana) - useful for logs    
[grafana and kibana comparison](https://www.reddit.com/r/sysadmin/comments/4av2r3/grafana_vs_elk/)    
FloVis (https://web.cs.dal.ca/~sbrooks/projects/NetworkVis/index.html)   
Flow Inspector (https://github.com/webholics/flow-inspector)   
Network Measurement Virtual Observatory (http://nm.vo.elte.hu/)   
Untangle Internet Content (IC) Control (https://www.untangle.com/ic-control/)   
NetDecoder (http://www.fte.com/products/NetDecoder-releasenotes.aspx)   
PacketsDump (http://www.ids-sax2.com/PacketsDump.htm)    
[Spring flo](https://docs.pivotal.io/spring-flo/)    

#### GitHub Help ####
Wiki Mgmt (http://nerds.inn.org/2014/05/19/applying-git-to-github-wikis/#fn-1)   
https://github.com/gollum/gollum/wiki   
Adding images in Wiki repo, http://nerdwin15.com/2013/08/adding-images-to-github-wiki-repo/

#### BPF/LSF in Linux ####
https://www.kernel.org/doc/Documentation/networking/filter.txt   
http://man7.org/linux/man-pages/man8/tc-bpf.8.html   
http://www.linuxjournal.com/article/4659 (linux socket filter)   
http://www.cs.columbia.edu/~nahum/w6998/lectures/vpk-columbia-nsdi-lsf.pdf

### NoSQL Databases ####
http://kkovacs.eu/cassandra-vs-mongodb-vs-couchdb-vs-redis   
http://www.infoworld.com/article/2848722/nosql/mongodb-cassandra-hbase-three-nosql-databases-to-watch.html   
http://db-engines.com/en/ranking   
[ObjectDB](http://www.objectdb.com/) - Object DBMS with in-memory and server modes    

### Testing ###
[Apache JMeter](http://jmeter.apache.org/index.html)    
[Grinder](http://grinder.sourceforge.net/)
[jacoco + coveralls](https://github.com/trautonen/coveralls-maven-plugin)    
code quality tools - [qulice](http://www.qulice.com/), [sonarqube](https://www.sonarqube.org/), [ckjm](https://github.com/dspinellis/ckjm)        
[Spring Tests](https://docs.spring.io/spring/docs/3.2.4.RELEASE/spring-framework-reference/html/testing.html#spring-mvc-test-framework)    
Tests for web content layout in a browser. See [reftests](http://web-platform-tests.org/writing-tests/reftests.html), [web platform tests](http://web-platform-tests.org/) and [wptrunner](https://github.com/w3c/wptrunner)    
Server-side unit tests - [oracle tutorial](http://www.oracle.com/technetwork/articles/server-side-unit-tests-096611.html), [servlets](http://blog.mental.ninja/2007/12/testing-servlets-with-junit.html)    

### protocol graph manager ###
mxgraph - [github](https://github.com/jgraph/mxgraph), [website](https://jgraph.github.io/mxgraph/)    
[draw.io](https://github.com/jgraph/draw.io) - an open-source servlets web application that uses mxgraph    
[Jgraphx](https://github.com/jgraph/jgraphx) - server-side equivalent of mxgraph; integrates tightly with mxgraph    
cytoscape.js - [website](http://js.cytoscape.org/)    
[mermaid](https://github.com/knsv/mermaid) - Online FlowChart and Diagrams Editor    
[Comparison of diagramming libraries](http://modeling-languages.com/javascript-drawing-libraries-diagrams/)    
[Gojs](http://gojs.net/latest/index.html) - Interactive JS diagrams in HTML; the [statechart](http://gojs.net/latest/samples/stateChart.html) representation is likely to be useful. This is a commercial software.    
[RedHat jBoss BPM Suite](http://developers.redhat.com/products/bpmsuite/overview/)    
[RedHat jBoss BRM Suite](http://developers.redhat.com/products/brms/get-started/)    
Drools - Java Rule Engine - [website](http://www.drools.org/), [GitHub](https://github.com/droolsjbpm/drools)    
[List of Java Rules Engines](https://java-source.net/open-source/rule-engines)    

### Wireshark ###
[source code](https://code.wireshark.org/review/gitweb?p=wireshark.git;a=tree), [documentation](https://code.wireshark.org/review/gitweb?p=wireshark.git;a=tree;f=doc;h=89732738f570843e5b520faa4d98c28ad8d73ace;hb=HEAD), development - [1](https://wiki.wireshark.org/Development), [2](https://www.wireshark.org/develop.html), [architecture](https://code.wireshark.org/review/gitweb?p=wireshark.git;a=blob;f=doc/README.design;h=7b9fc586ccef5a2deb393c77e81cbd58fc3dce90;hb=HEAD)    

### Generic References ###
[List of open source Java tools / libraries](https://java-source.net/)    
Sakai Project, an Inspiration - [github](https://github.com/sakaiproject/sakai), [website](https://sakaiproject.org/)    
[Idyll](https://github.com/idyll-lang/idyll) - Interactive Document Language in Markdown    
[Java Lite](http://javalite.io/) - light-weight Java Web App framework    
socket.io - [Github](https://github.com/socketio), [p2p](https://github.com/socketio/socket.io-p2p)    
JSON - [streaming json using oboe.js](http://oboejs.com/)    
PlantUML for text to UML - [code](https://github.com/plantuml/plantuml), [website](http://plantuml.com/), [online](https://www.planttext.com/), [review](http://danlebrero.com/2017/04/06/documenting-your-architecture-wireshark-plantuml-and-a-repl/)    
UMLGraph - [code](https://github.com/dspinellis/UMLGraph), [docs](https://www.spinellis.gr/umlgraph/doc/index.html), [website](https://www.dmst.aueb.gr/dds/umlgraph/)    
[gi](https://github.com/dspinellis/gi) - git based issue management system    
backbone - [tutorial](http://www.codeproject.com/Articles/795965/BackBone-Tutorial-Part-Introduction-to-Backbone-Js), [website](http://backbonejs.org/), [mvc perspective](https://lostechies.com/derickbailey/2011/12/23/backbone-js-is-not-an-mvc-framework/)     
[Apache XMLGraphics libraries](https://xmlgraphics.apache.org/) - has Batik and FOP libraries which are good at manipulating and rendering SVG and PDF documents.    
[Apache Beam](https://beam.apache.org/) - Implement batch and streaming data processing jobs that run on any execution engine.    
[particle.js](https://github.com/VincentGarreau/particles.js) - for displaying large, dynamic graphs    
Java Naming and Directory Interface (JNDI) - [Java World review](https://www.javaworld.com/article/2076888/core-java/jndi-overview--part-1--an-introduction-to-naming-services.html), [Oracle trail](https://docs.oracle.com/javase/jndi/tutorial/trailmap.html), [Java EE in aNutShell](https://docstore.mik.ua/orelly/java-ent/jenut/ch06_02.htm)     