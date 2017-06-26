## Master
This branch hosts the latest stable code which should be used by someone for installation.

## Dev
This branch holds the code that is development currently and should be used by the developers. 

## protocol-yaml
Mostly old code as of May-2016 with one extra package named `in.ac.bits.protocolanalyzer.protocol_new`. This package is a complete rewrite of the `protocol` package. It depends on YAML parse graph input instead of P4 language. This should be integrated into the mainline.    
(Tests for the `protocol_new` package are in @prasadtalasila's Gmail Inbox. The tests need to be integrated into the software as well.)

## lcn2017

Code used for generating data for paper submitted to IEEE Local Computer Networks 2017. It also contains the sample Spring Unit tests written for AnalysisRepository and SaveRepository classes.