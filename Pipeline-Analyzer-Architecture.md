(Merge with https://github.com/prasadtalasila/PacketAnalyzer/wiki/Analyzer-Architecture)   

###Overview###
Analyzer module forms the backbone for the entire web application. The analyzer module is responsible for taking in a filtered stream of packets and analyzing these packets. The filtered packets can come from two sources, namely the live network interface or a pcap file. The *libpcap* kernel module is utilized for providing the requisite filter functionality. In the parlance of Wireshark lingo, the filter discussed so far is referred to as capture filter.

The analyzer module takes in the filtered stream of packets, performs protocol detection and analysis on the packets, and persists (stores) the result in the database. Apart from the pcap file, The analyzer module also takes the protocol parse graph as input. Now let us take an overview of each of the components of the analyzer module.


The protocol parse graph is represented using the parse graph representation of the P4 language.


####Protocol Parse Graph####
The idea of protocol parse graph is a very old one [Mogul1987, McCanne1993]. A variation of protocol parse graph called Berkeley Packet Filter (BPF) is used in the tcpdump [TCPDump], Linux socket filter [LSF]. In these instances, the parse graph is typically used to select packets of interest. Our purpose is to parse the incoming packets in order to detect the protocol stack of the packet. Most of the networking equipment uses protocol parse graphs in order to extract the headers of different protocols. A sample protocol parse graph taken from [Gibb2013] is shown below.

![protocol parse graph](https://raw.githubusercontent.com/wiki/prasadtalasila/PacketAnalyzer/img/protocol-parse-graph.png)



The entire Analyzer module can be visualized as a graph where each Layer Analyzer is a node and is connected to nodes of its previous and next layers. Since all network layers form a partially ordered set, each node will send the packet to nodes corresponding to next network layer only. This ensures that there is no repetition in analysis. The nodes will be of two types. Layer Analyzer Node and Custom Analyzer Node. The roles of each type of node are described below.

###Pipeline Diagram###
![Pipeline diagram](https://github.com/prasadtalasila/PacketAnalyzer/blob/master/data/img/parser-pipeline.png)



###Generic Analyzer Cell###
![generic analyzer cell](https://github.com/prasadtalasila/PacketAnalyzer/blob/master/data/img/generic-cell.png)

###Sequence Diagram###
![sequence diagram](https://github.com/prasadtalasila/PacketAnalyzer/blob/master/data/img/cell-sequence-diagram.png)


**References**
1. [Mogul1987] Mogul, J., Rashid, R. and Accetta, M., 1987. The packer filter: an efficient mechanism for user-level network code (Vol. 21, No. 5, pp. 39-51). ACM.
2. [McCanne1993] McCanne, S. and Jacobson, V., 1993, January. The BSD packet filter: A new architecture for user-level packet capture. In Proceedings of the USENIX Winter 1993 Conference Proceedings on USENIX Winter 1993 Conference Proceedings (pp. 2-2). USENIX Association.
3. [TCPDump] http://www.tcpdump.org/
4. [LSF] https://www.kernel.org/doc/Documentation/networking/filter.txt
5. [Gibb2013] Gibb, G., Varghese, G., Horowitz, M. and McKeown, N., 2013, October. Design principles for packet parsers. In Architectures for Networking and Communications Systems (ANCS), 2013 ACM/IEEE Symposium on (pp. 13-24). IEEE.
6. 