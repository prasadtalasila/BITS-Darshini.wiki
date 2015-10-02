# Filters and Pipes

Analyzers internally implement filters and pipes architecture where packet is passed through pipes which has filters analyzing it layer by layer. Each filter is responsible for analyzing one network layer of the packet. Packet header decides the layer and the protocol for analysis. A filter can have multiple hooks that analyze and process information relevant to that hook. Multiple hooks attach to one filter and analyze smaller parts of the header that the filter is supposed to process.

The packet along with the information processed in one filter is passed to the next filter through the pipe. The next filter starts analysis according to the header specified. The filters do a bare minimum analysis of packet themselves and the hooks get packet along with the bare minimum analysis from filter. The hook can process the data further.

The link to hook and pipe is different with respect to the data it is supposed to analyze. Hooks for a particular filter are allowed to analyze only the header specified for the filter. Once the packet is passed to next filter through pipe, the same header should never be analyzed again.

In short - hook link --> analyze same header.
           pipe link --> analyze different header that hasn't been analyzed before.


![diagram](https://github.com/prasadtalasila/PacketAnalyzer/blob/master/data/img/pipe_filter.jpg)

# Pub Sub


