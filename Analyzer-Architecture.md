(Merge with https://github.com/prasadtalasila/PacketAnalyzer/wiki/Pipeline-Analyzer-Architecture)   

#  Overview
The entire Analyzer module can be visualized as a graph where each Layer Analyzer is a node and is connected to nodes of its previous and next layers. Since all network layers form a partially ordered set, each node will send the packet to nodes corresponding to next network layer only. This ensures that there is no repetition in analysis. The nodes will be of two types. Layer Analyzer Node and Custom Analyzer Node. The roles of each type of node are described below.

#  Layer Analyzer Node
The Layer Analyzer is like a filter in the packet cascade pipeline. It corresponds to a single network layer. It takes two inputs. One is the packet along with all the analysis from the previous node, and the connection information needed for persistence. The Pcap packet it receives has a header corresponding to the network layer this analyzer is made for. It reads the header, marks the payload data of the packet and makes a basic analysis of the packet. After this is done, it gives output to two components. The Custom Analyzer gets the packet with same level header marked, and the payload subscribers(next local analyzer nodes) get the packet with Payload data marked along with connection information for persistence.

# Custom Analyzer Node
The Custom Analyzer corresponds to a single Protocol in the Network Layer it is connected to. This Analyzer has two inputs. The input from Layer Analyzer that includes pcap packet and connection information. It only analyzes the packet corresponding to header of its layer. It persists its analysis and goes out of scope once this is done. Unlike Layer Analyzer, it does not give any output to any other node.


# Filters and Pipes

Analyzers internally implement filters and pipes architecture where packet is passed through pipes which has filters analyzing it layer by layer. Each filter is responsible for analyzing one network layer of the packet. Packet header decides the layer and the protocol for analysis. A filter can have multiple hooks that analyze and process information relevant to that hook. Multiple hooks attach to one filter and analyze smaller parts of the header that the filter is supposed to process.

The packet along with the information processed in one filter is passed to the next filter through the pipe. The next filter starts analysis according to the header specified. The filters do a bare minimum analysis of packet themselves and the hooks get packet along with the bare minimum analysis from filter. The hook can process the data further.

The link to hook and pipe is different with respect to the data it is supposed to analyze. Hooks for a particular filter are allowed to analyze only the header specified for the filter. Once the packet is passed to next filter through pipe, the same header should never be analyzed again.

In short - hook link --> analyze same header.
           pipe link --> analyze different header that hasn't been analyzed before.


![diagram](https://raw.githubusercontent.com/wiki/prasadtalasila/PacketAnalyzer/img/pipe_filter.jpg)

# Pub Sub

Each analyzer layer is designed to follow Publisher Subscriber design pattern. Each layer has a generic analyzer and multiple _hooks_ which perform specific analysis. These together are treated as a single entity namely a **cell**. These cells are the _filters_ in the Pipes and Filters architecture discussed in the previous section. Currently there is only one [eventbus](https://github.com/google/guava/wiki/EventBusExplained) which has the generic analyzers in the role of a publisher and custom hooks in the role of subscribers.

Whenever a cell receives a packet, either passed on from the previous cell or from the _tap_ in case of first cell, it treats it as an **event**. The generic analyzer then performs a simple analysis and wraps the relevant objects in a corresponding event object. This event object is then _posted_ to the corresponding eventbus. The hooks which are subscribed to corresponding eventbus receive the event object and can proceed to perform their own custom analysis.

**Factory method** design pattern is observed for an eventbus of a layer.  

If users want to add a **custom analyzer** as a hook in a particular cell, they have to create a class which has the following method -

    @Subscribe
    public void analyzeCustomLayer (XYZLayerEvent event) {
        //do stuff
    }

If users want to add their own **cell** then they have to define following entities -

* **Generic Analyzer** - The first point of interception of packets
* **Layer Event** - Corresponding event object for that layer which wraps all the essential objects in order to be analyzed by custom hooks attached to it.
* **EventBus** - Autowire the _EventBusFactory_ instance. Create the eventBus with a specific unique id (which is a string) using getEventBus(String id) method.

Hooks can be defined and attached as described above.