#About
This page lays out the API developed to achieve RESTful communication between front-end (client in browser) and back-end (java classes in server). Spring controllers are developed in the backend to interact with the models which interact with other java classes and database. These controllers respond to specific ajax request from the client side with specific URLs. All such APIs are listed below - 

## Home - "/"
This is the first view for the application. The specific controller sensitive to this URL returns the [index.html](https://github.com/prasadtalasila/PacketAnalyzer/blob/backend/src/main/webapp/WEB-INF/view/index.html) file. This view prompts the user to log in to the application.

## Login - "/signup"
**RequestBody** - JSON object _{email : String ; password : String}_     
**ResponseBody** - JSON object _{status : String}_    

Email and passwords entered by user are wrapped in an JSON object and sent as request-body. Corresponding credentials (or to be more specific, their hashes) are created in the server. If the credentials are unique and email is not already taken, then status is set _success_ otherwise _failure_.

## Login - "/signin"
**RequestBody** - JSON object _{email : String ; password : String}_     
**ResponseBody** - JSON object _{status : String ; loginHash : String}_    

Email and passwords entered by user are wrapped in an JSON object and sent as request-body. Corresponding credentials (or to be more specific, their hashes) are checked against database in the server. If the credentials are valid then status is set _success_ otherwise _failure_. If the status is set as _success_ then server also sends back a _loginHash_ which is a SHA-256 hash whose significance is known only to server. This hash is stored in Cookies for that browser-window and serves as the status of _logged in_. When this hash is cleared from Cookies, user is considered logged out of the application.

## Protocol Graph Validation - "/session/validate"
**RequestBody** - JSON object _{experimentId : int ; graph : JSON object}_     
**ResponseBody** - JSON object _{experimentId : int ; session : [Session](https://github.com/prasadtalasila/PacketAnalyzer/blob/backend/src/main/java/com/bits/protocolanalyzer/analyzer/Session.java) ; validationStatus : boolean ; validationRemark : String}_    


This AJAX request is to validate the protocol graph made by user by drag-dropping and connecting various protocol objects. This graph, if valid will be used in configuring Analyzer cell linkages. The structure of this JSON object will be as follows -         
_{fromProtocol : toProtocol ; fromProtocol : toProtocol ; ..}_      
where each key/value is the string identifying protcol object being drag-dropped in the UI. Each key value pair represents one edge in the graph.     
This graph object is parsed in the server. If there is any misconfigured edge/node then _validationStatus_ is set as false and corresponding error message is set in _validationRemark_ in the ResponseBody. In this case, _session_  object will be null.    
If the graph is validated, then a session will be created with corresponding cells configured and linked with each other. This session object will be set in ResponseBody along with corresponding _validationStatus_ and _validationRemark_.      


## Pcap File Analysis - "/session/analyze"
**RequestBody** - JSON object (Same as that of **ResponseBody** for _/validate_ API)      
**ResponseBody** - JSON object _{packetCount : long ; analysisStatus : boolean}_    

The purpose of of using the same JSON object in the RequestBody as that of return by _/validate_ API is to obtain the _Session_ object constructed after validation. This object contains all the pipeline configuration. Session object will kickstart the pcap file reading and subsequent analysis process by starting new threads and synchronizing them etc. As soon as pcap file reading is finished, total number of packets read count will be returned. In almost every case, reading finishes faster than analysis and hence _analysisStatus_ is set as false.