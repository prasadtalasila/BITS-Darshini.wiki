**GOALS**

1. Increase throughput for the application and perform detailed performance tests    
2. Improve the frontend UI to demonstrate collaborative workbench nature of the application     
3. Modify the application suitably for concurrent analysis    

Apart from above points, the following goals need to be fulfilled:

4. Remove the dependence on pcap4j    
5. Make the code base TDD compliant by writing unit, functional and stress tests    
6. Integrate the protocol plugin compilation step into the project    



***

**ISSUES:**

* Internet required for application to run.
* ElasticSearch keyspace security settings. Credentials visible to everyone currently.
* "Error running experiment. Please try again later." when tomcat heap memory gets exceeded.
* Repeated validation of P4 file in a session.

***

**MEMORY MANAGEMENT:**

* Running an experiment for a pcap with size 150MB(approx) requires 750MB(approx) of JVM memory. The growth of required heap space for increasing pcap sizes is linear in nature.
* Through VisualVM, it is observed that almost 50-60% of the memory is used by byte[] and char[].
* All custom analyzers in the program use byte[]. This explains the orphans of it in memory.
* Pcap4j's Packet.java also internally uses byte[].
* IndexQuery has String type properties and can lead to the excessive user of char[].

When running the experiments with queues sizes of:
1. 100
2. 10,000 
and plotting visualization of 'packets in bucket' vs 'time', we see that queues are being utilized properly and the buckets are getting filled.

Elastic Search (ES):
* On consecutive runs of the experiment (with same and different pcap sizes), it is noted that on the first run, the ES takes 3-4 seconds as a warm-up time to start saving.
* Examination of the log file also shows that the SaveRepository thread is called only at the very end of the experiment after the analysis. This explains the large JVM memory usage. Ideally, this should run concurrent with the analysis.


**ToDos:**

Week 2 goals:

* VisualVM completion: Heap + GC
* Packet package refactoring (put PcapAnalyzer and PacketWrapper in Packet package)
* Write Tests

Later:

* Refactor the entire Protocol thing.
* Map protocols to pipeline stages through external file.
* GenericEvent interface in event package.
* Add Custom Protocol Support: Any incoming custom protocols must update the protocol supergraph (Hardcoded right now).
* Try refactoring ProtocolGraphParser and GraphParser
* In PcapAnalyzer, getPacketType() must be generic enough to handle multiple link layer protocols.
* Right now ElasticSearch is running on TomCat... Moving it outside might speed things up and improve throughput.
* Arrange for error message if URL is not supported.

**NOTES:**
	
* PcapAnalyzer and PacketWrapper depend on pCap4j.

## Client-Side ##
**ISSUES:**

* ~~Refactor Authentication code in main.js~~ [#4b1d8cb](https://github.com/prasadtalasila/BITS-Darshini/commit/4b1d8cb3cc9d642669590350bcac89b4876a5694)
* ~~Base-view to handle common events across multiple views~~ [#2fdf4cf](https://github.com/prasadtalasila/BITS-Darshini/commit/2fdf4cff84f4d4644cc88e317b67c023a4216f2f)
* Proper error handling including invalid urls (login, elasticsearch error, p4 validation error).
* Redesign the UI
  * `Load Experiment` should load previous experiments. This might also include sharing work with other users.
  * Highlight the packets selected, and display the details in an accordian format for multiple protocols
  * Other components with an intuitive menu, logged user details, skins etc.
  * Tests
  * ~~Code editor to added p4 graphs~~ [#6990c14](https://github.com/prasadtalasila/BITS-Darshini/commit/6990c1449a19e0658fc3f067bf2654b18acf021e)
* Modularize repetitive functions/events. Increase the code-climate GPA.
* Verify graph-validation function in config-playground-view.js and separate the validation logic into a separate module.
* Put all persistence code in separate module and decouple from the rest of the code base.
* Minimize package dependencies. Include a package manager for front-end, probably bower.
* Minor Issues:
  * login-view.js, 21: HTTP method to GET
  * experiment-view.js: attachBtn and its function
  * Match html element names with event classes.