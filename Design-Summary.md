Packet Analyzer project aims to classify and analyze the network packets. This is done by recognizing all the protocol headers that the packet has and storing relevant information of the packet. 

To analyze the packet type, make an interface containing all methods for packet analysis of a particular protocol. This makes the design scalable and a new plugin has to inherit those methods from Interface and implement them for any protocol to analyze.

The design blocks must be input block, packet detector, packet analyzer, dynamic storage and GUI.
input block has packets from file or any other source that it dynamically stores.
Packet Detector detects the protocols from the stored packets and passes the packets to analyzers.
Analyzers of each protocol take the packet and extract relevant information of that protocol and pass the packet ahead.

The Analyzer must be flexible such that it reads only a part of packet it is concerned with.
Example, if the packet has HTTP, TCP and IP, then the IP analyzer will read the maximum part of packet. TCP analyzer will read part of packet that is subset of the previous analyzer and so on.

Refer BRO-IDS and wireshark implementations.