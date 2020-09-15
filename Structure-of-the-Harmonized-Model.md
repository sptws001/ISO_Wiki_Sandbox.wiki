This page describes the structure of the Harmonized Model. The described structure shall also be used for new standard projects. 

See also the [ISO/TC211 Wiki on best practices for modelling geographic information in UML](https://github.com/ISO-TC211/UML-Best-Practices/wiki) for articles describing best practices for modelling geographic information in UML

## Main package structure
The Harmonized Model is organized with three main packages: "ISO TC211", "OGC" and "Other ISO Standards". 

![Main package structure](https://github.com/sptws001/ISO_Wiki_Sandbox/tree/master/WikiIllustrations/MainPackages.png)

## Standards packages structure
Each standard has a main subpackage under the main package "ISO TC211". Within each of these subpackages, there is one package for each part and edition of the standard.

The standards main packages are and shall always be named with a specific structure: 
> ISO [standard number] [Main standard name] e.g. "ISO 19110 Methodology for feature cataloguing"

Each standard part/edition package are and shall always be named with a specific structure: 
> ISO [standard number]-[part number] Edition [Edition number] - e.g. "ISO 19110 Edition 2" or "ISO 19115-1 Edition 1"

![Standards package structure](https://github.com/sptws001/ISO_Wiki_Sandbox/tree/master/WikiIllustrations/SubStructure.png)

### [Prefixes used in the model](https://github.com/ISO-TC211/HMMG/wiki/Prefixes)
Prefixes are used frequently throughout the Harmonized Model and refer to specific standards. This page lists the current prefixes in use and the standards to which they refer.

## Tagged values
Each package has additional tagged values to help identify the individual standard, part and edition:
[Package tagged values](https://github.com/ISO-TC211/HMMG/wiki/Package-tags-in-the-Harmonized-Model)

## Modelling
ISO/TC211 models shall be modelled according to [ISO/TC211 Best Practices for modelling geographic information in UML](https://github.com/ISO-TC211/UML-Best-Practices/wiki).
