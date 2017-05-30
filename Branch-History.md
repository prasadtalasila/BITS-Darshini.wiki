## Master
This branch hosts the latest stable code which should be used by someone for installation.

## Dev
This branch holds the code that is development currently and should be used by the developers. 

## gh-pages
This branch holds the code documentation and the maven report site. At present, it is empty.

## protocol-yaml
Mostly old code as of May-2016 with one extra package named `in.ac.bits.protocolanalyzer.protocol_new`. This package is a complete rewrite of the `protocol` package. It depends on YAML parse graph input instead of P4 language. This should be integrated into the mainline.    
(Tests for the `protocol_new` package are in @prasadtalasila's Gmail Inbox. The tests need to be integrated into the software as well.)

## experiment
Code as worked on by @anuragrai. Most of it has been integrated into lcn2017, except for the following commits.

* javadoc in [AnalysisRepository and SaveRepository](https://github.com/prasadtalasila/BITS-Darshini/commit/94055ae335969288d95bde33462f4ebc5f5f01b3)
* pcap size in [Session.java](https://github.com/prasadtalasila/BITS-Darshini/commit/a8364dd4e3aaa961e33bce13a0be5eb5aefcff0c)
* [maven reports publish to gh-pages](https://github.com/prasadtalasila/BITS-Darshini/commit/630091f1666b7e95dd6c6f82dd5d540658b70671) - not working
* [log4j.properties](https://github.com/prasadtalasila/BITS-Darshini/commit/7d9a64fb6c14538b888030fa03740bd74b423b3f) - not sure why this is still needed.

## material

Work done by Sebastin Santy on developing material-based front end. All the commits on this branch have been rebased and committed on dev branch. There is no new code / features on this branch.

## lcn2017

Code used for generating data for paper submitted to IEEE Local Computer Networks 2017. It also contains the sample Spring Unit tests written for AnalysisRepository and SaveRepository classes.