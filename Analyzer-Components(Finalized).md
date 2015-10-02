#  Overview
The entire Analyzer module can be visualized as a graph where each Layer Analyzer is a node and is connected to nodes of its previous and next layers. Since all network layers form a partially ordered set, each node will send the packet to nodes corresponding to next network layer only. This ensures that there is no repetition in analysis. The nodes will be of 2 types. Local Analyzer Node and Custom Analyzer Node. The roles of each type of node are described below.

#  Layer Analyzer Node
The Layer Analyzer is like a filter in the packet cascade pipeline. It corresponds to a single Network Layer. It is takes 2 inputs. One is the packet along with all analysis from the previous node, and the connection information needed for persistence. The Pcap packet it receives has a header corresponding to network layer this analyzer is made for. It reads the header, marks the payload data of the packet and makes a basic analysis of the packet. After this is done, it gives output to 2 components. The Custom Analyzer gets the packet with same level header marked, and the payload subscribers(next local analyzer nodes) get the packet with Payload data marked along with connection information for persistence.

# Custom Analyzer Node
The Custom Analyzer is corresponds to a single Protocol in the Network Layer it is connected to. This Analyzer has 2 inputs. The input from Layer Analyzer that include pcap packet and connection information. It does analysis on the packet corresponding to header of its layer only. It persists its analysis and goes out of scope once this is done. Unlike Layer Analyzer, it does not give any output to any other node.

The following diagrams give a greater clarity of the design of analyzers