
1. ArrayBlockingQueue used in [AnalyzerCell.java](https://github.com/prasadtalasila/BITS-Darshini/blob/dev/src/main/java/in/ac/bits/protocolanalyzer/analyzer/AnalyzerCell.java) is leading to extreme form of synchronization between consecutive stages of a pipeline. This synchronization is observed when we have the ArrayBlockingQueue filled to the capacity of 100 packets.
1. The [AnalysisRepository](https://github.com/prasadtalasila/BITS-Darshini/blob/dev/src/main/java/in/ac/bits/protocolanalyzer/persistence/repository/AnalysisRepository.java), [SaveRepository](https://github.com/prasadtalasila/BITS-Darshini/blob/dev/src/main/java/in/ac/bits/protocolanalyzer/persistence/repository/SaveRepository.java) and [ElasticSearchConfig](https://github.com/prasadtalasila/BITS-Darshini/blob/dev/src/main/java/in/ac/bits/protocolanalyzer/persistence/repository/ElasticsearchConfig.java) classes use factory classes to create objects inside the methods. This leads to untestable code.
1. Each [Generic Analyzer Cell](https://github.com/prasadtalasila/BITS-Darshini/blob/b68e10745dce20cbb3107df43750325bd2ca5752/src/main/java/in/ac/bits/protocolanalyzer/analyzer/AnalyzerCell.java) gives a packet to the next cell on [line-174](https://github.com/prasadtalasila/BITS-Darshini/blob/b68e10745dce20cbb3107df43750325bd2ca5752/src/main/java/in/ac/bits/protocolanalyzer/analyzer/AnalyzerCell.java#L174). The packet is offered on a time-bound basis (please see [line-111](https://github.com/prasadtalasila/BITS-Darshini/blob/b68e10745dce20cbb3107df43750325bd2ca5752/src/main/java/in/ac/bits/protocolanalyzer/analyzer/AnalyzerCell.java#L111)). This arrangement has the potential to lose packets between pipeline stages.
1. The packet reception part of AnalyzerCell.java uses poll() method which sporadically gives `null` values. This is giving raise to thread exceptions and incorrect program termination.
1. During the packet processing, a custom analyzer can receive a packet, determine the payload, copy the headers and pass on the packet to the next stage in the pipeline. This is the principle of fast path - slow path applied to analyzer cell itself. In order to make this possible, the analyzer cell may need to have threads in itself. Rather, the custom analyzers need to be active threads.
1. Update all the dependencies to the latest versions.
1. Move the application configuration variables to correct locations, see [issue #90](https://github.com/prasadtalasila/BITS-Darshini/issues/90).
1. The Experiment run by Session class does not indicate its status of completion to anyone. It is better to convert all the Runnable classes to Callable with Futures so that the completion status can be enquired from with in and outside the Session class.    
    Without such a facility, we have to poll the Elastic Search in order to find out the completion status of the experiment. Please see issues [#95](https://github.com/prasadtalasila/BITS-Darshini/issues/95), [#109](https://github.com/prasadtalasila/BITS-Darshini/issues/109).
1. When two experiments are started concurrently, the event bus of the custom analyzers get changed. All the event bus wirings / mappings of custom analyzers belonging of generic analyer cell get changed to the last created event bus. As expected, the last created event bus is the internal event bus of generic analyzer cells belonging the last created experiment. As a result, the elastic search queries from all experiments go to AnalysisRepository of last experiment. Thus only last created experiment finishes; none of the other experiments finish.    
    Carefully check the autowiring of all event buses in an experiment. They should all be unique across the application.

### Future Improvements (after testing, refactoring and bug fixes)
1. Support for new protocols, [see issue #36](https://github.com/prasadtalasila/BITS-Darshini/issues/36).
1. Integration of ElasticStack into the project, [see issue #28](https://github.com/prasadtalasila/BITS-Darshini/issues/28).
1. Secure access to Elastic Search stack, see issue [#42](https://github.com/prasadtalasila/BITS-Darshini/issues/42), [#55](https://github.com/prasadtalasila/BITS-Darshini/issues/55).
1. Dynamic loading of new custom protocol analyzers, [see issue #38](https://github.com/prasadtalasila/BITS-Darshini/issues/38).
1. **Front-end work**
    1. Display all the analyzed protocols in the packet, see [issue #85](https://github.com/prasadtalasila/BITS-Darshini/issues/85).
    1. Sign up error on front page, see issues [#46](https://github.com/prasadtalasila/BITS-Darshini/issues/46), [#76](https://github.com/prasadtalasila/BITS-Darshini/issues/76).
    1. Retain focus on the selected packet, [see issue #86](https://github.com/prasadtalasila/BITS-Darshini/issues/86).
    1. Smooth loading of analysis view, [see issue #91](https://github.com/prasadtalasila/BITS-Darshini/issues/91).
    1. Remote access to Darshini application, [see issue #108](https://github.com/prasadtalasila/BITS-Darshini/issues/108).
    1. Sharing of experiments with other researchers, [see issue #87](https://github.com/prasadtalasila/BITS-Darshini/issues/87).
    1. Configurable Elastic Search location for front end, see [issue #129](https://github.com/prasadtalasila/BITS-Darshini/issues/129).
    1. Input validation on all pages of front-end, [see issue #39](https://github.com/prasadtalasila/BITS-Darshini/issues/39).
    1. Integrate markdown editor into the experimental description page. The editor must support text and code editing for P4 graphs, see issues [#99](https://github.com/prasadtalasila/BITS-Darshini/issues/99), [#104](https://github.com/prasadtalasila/BITS-Darshini/issues/104).
    1. Keyboard navigation of the webpages, [see issue #77](https://github.com/prasadtalasila/BITS-Darshini/issues/77).
1. Move all the model (data structure) logic to the backend, see [issue #126](https://github.com/prasadtalasila/BITS-Darshini/issues/126). 
1. Scripts for common tasks, see [issue #72](https://github.com/prasadtalasila/BITS-Darshini/issues/72).
1. Architectural lessons from other projects, [see issue #16](https://github.com/prasadtalasila/BITS-Darshini/issues/16).
1. Dynamic switching of persistence mode with multi-DB support, see [issue #98](https://github.com/prasadtalasila/BITS-Darshini/issues/98).
1. Elastic Stack optimization, see [issue #51](https://github.com/prasadtalasila/BITS-Darshini/issues/51).
