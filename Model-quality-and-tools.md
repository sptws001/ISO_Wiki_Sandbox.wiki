# Model quality and tools

Model package (collection of models developed in support of a standard) quality assessment occurs are various points throughout the package life cycle:

* during model development
* as part of the integration with the Harmonized Model
* post-implementation during model use and part of regular/ad-hoc maintenance supported by HMMG

Model quality management activities typically involve a mix of manual, automated, and semi-automated processes. Enterprise Architect provides a number of facilities to support this work, and many community tools have been developed to leverage these capabilities.

## Types of model quality activities

In general, the following types of model checks should be performed by project teams and HMMG:

* **basic UML conformance checks** - presence of names, definitions, uniqueness of names, no orphan elements, ...
* **conformance tests** - tests identified in individual standards
* **other practices** - informal or defacto best practices such as "all concepts must be present in at least one model diagram", ...

## Implementation of quality checks

Enterprise Architect provides a number of core facilities in which to implement and/or execute model quality tests. Furthermore, a number of teams have developed test suites to support more systematic model quality control.

The three most common methods for implementing quality checks in Enterprise Architect are:

* **model searches**
* **model scripts**
* **Enterprise Architect add-ins**

## Model searches

Model searches are implemented within Enterprise Architect using either simple filters against common fields for the element type, or as SQL queries which access the underlying database tables in the model repository. The advantage of model searches is that useful seaches can be developed without in-depth knowledge of SQL, and search results can be configured to enable the user to navigate directly to elements returned by the search (e.g. classes with missing names, etc.).

## Model scripts

For more sophisticated checks that cannot be handled through model searches, model scripts are one of two common alternatives. A model script is a program, so knowledge of JavaScript, VBScript, or JScript is required. The advantage of model scripts is that they allow the user to implement more complex checks that would be more difficult or impossible to implement using model searches, supports advanced navigation through the model repository, and supports more sophisticated feedback and exception handling.

## Enterprise Architect add-ins

Enterprise Architect add-ins are the most advanced option for implementing model quality checks and other logic. Not only can add-ins use used to package and exchange model searches, they are commonly used to package logic developed external to Enterprise Architect, using languages such as Java or .NET. The advantage of an Enterprise Architect add-in is that it can implemented such that it is de-coupled from the model repository. It is necessary to register the add-in with Enterprise Architect and enable it, but the code is maintained in one location and avoids the synchronization issues that can occur with scripts stored directly within the model repository.

## Implementation of quality related checks

The following pages will outline where required and recommended checks and quality reports have already been identified and implemented.