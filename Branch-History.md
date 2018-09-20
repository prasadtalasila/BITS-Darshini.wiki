## Master
This branch hosts the latest stable code which should be used by someone for installation.

## Dev
This branch holds the code that is development currently and should be used by the developers. 

## Working-Commit
This branch points to the last working commit on the dev branch (around Nov 2017) before it broke. The reason for the break is still unknown but we know that it was caused due to an incomprehensive test-suite in place on Travis CI. A more comprehensive test-suite has now been developed on the current dev branch. Refer [Issue # 186](https://github.com/prasadtalasila/BITS-Darshini/issues/186) for more details.

## Unit-Integration-Tests
This branch holds numerous unit and integration tests that were written onto the dev branch starting from Nov 2017. One(or more) commits on this branch caused the dev branch to break, but they are yet to be identified. Refer [Issue # 186](https://github.com/prasadtalasila/BITS-Darshini/issues/186) for more details.

## protocol-yaml
Mostly old code as of May-2016 with one extra package named `in.ac.bits.protocolanalyzer.protocol_new`. This package is a complete rewrite of the `protocol` package. It depends on YAML parse graph input instead of P4 language. This should be integrated into the mainline.    
(Tests for the `protocol_new` package are in @prasadtalasila's Gmail Inbox. The tests need to be integrated into the software as well.)

## lcn2017

Code used for generating data for paper submitted to IEEE Local Computer Networks 2017. It also contains the sample Spring Unit tests written for AnalysisRepository and SaveRepository classes.