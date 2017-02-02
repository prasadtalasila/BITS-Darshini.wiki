**ISSUES:**

* Internet required for application to run.
* ElasticSearch keyspace security settings. Credentials visible to everyone currently.
* "Error running experiment. Please try again later." when tomcat heap memory gets exceeded.
* Repeated validation of P4 file in a session.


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