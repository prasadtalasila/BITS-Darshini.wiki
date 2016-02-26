####User Story####
Give the measurement engineer the ability to read packets of interest from pcap file and analyze the packets.

***

###Use of P4 Language###
The advantages of using P4 language for a measurement software are to be discussed. The way the following concepts of P4 language get mapped to the packet parsing software also need to be discussed.

1. Header format specification (utilized on the server-side)
1. Parse graph (generated on client side)
1. Match table (null at present)
1. Action methods (store to DB at present)
1. Control (none at present)

The missing part is the semantic constraints on the header formats. P4 language need to be extended in this direction. There are already good ideas in the selected packet parsing language papers on this topic.


***


###Architecture###
The architecture section must explain the analyzer, session controller and MVC part of the web application. The top-level sub-sections would be,

1. Analyzer Cell
1. Session Controller
1. MVC Server
1. REST API with JSON Objects
1. MVC on Client-side

####Analyzer Cell####
The sub-section on the analyzer cell must talk about the following points.

1. Kinds of analysis performed -- generic and custom
1. Configuration specifications for generic analyzer and custom plug-ins
1. Event bus configuration
1. Queues
1. pipeline using threads


***

####Session Controller####
The sub-section on the session controller must talk about the steps involved in the P4 parse graph to pipeline generation. Some of these steps are:

1. Implicit capture filters (WHAT DOES THIS MEAN?)
1. Configuration of the cells
1. Queuing and linking

####MVC on Server-Side####
Not much to discuss here as this is a standard architecture. Only have to mention about the persistent data model and the linking with the MVC on client-side using REST API.


####REST API####
A sample structure of the REST API calls along with the JSON object formats.

####MVC on Client####
A general architecture of the Backbone JS library along with the sitemap. A table providing a short description of each of the pages. The techniques used to generate P4 parse graph from graph library needs to be discussed.

A few sample visualization techniques would be better here.



***

###Performance Results###
The following graphs are to be made for packet size increments of 100 bytes.    

1. Overall throughput
1. Queue grow sizes at all stages
1. Screenshots of the UI