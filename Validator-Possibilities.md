## Types of Validation

Validation should always occur as close to the thing being validated as possible.  Thus, for:

* converter code:  
  * test code should live in the same repository as the converter code. Includes
    * unit tests for "methods" in the code
    * integration tests for MARC snippets being run through the converter
    * integration tests for full MARC records being run through the converter.


### Converter Code correctness

The appropriate place for automated tests of converter code correctness is ... 

## Existing Validator Code

https://github.com/ld4l-labs/marc2rdf-validator

Code base to allow validation of particulars of RDF graphs produced by various converters, starting from explicit inline MARC data in rspec test code.  

Ruby RSpec is used as a means of testing and validating the classes and properties of data in the produced graphs.

Has hookups for these converters, but others could be added:
* Bibframe2:
  * Library of Congress marc2bibframe2 converter (https://github.com/lcnetdev/marc2bibframe2)
*  LD4L-Labs Biblioteko (http://biblioteko.org/) 
  * (https://github.com/ld4l-labs/bib2lod)
* Bibframe1:
  * Library of Congress marc2bibframe converter (https://github.com/lcnetdev/marc2bibframe)

