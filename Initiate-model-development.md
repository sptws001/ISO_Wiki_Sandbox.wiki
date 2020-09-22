## 1.0 Initiate model development or maintenance
When model development is initiated, setup steps may be required to prepare the Harmonized Model to accept the work undertaken by the editing team. This process outlines the critical steps required for each type of model development.

![Figure - Initiate model development](https://github.com/sptws001/ISO_Wiki_Sandbox/blob/master/WikiIllustrations/ModelDevelopmentWorkflow/HM-Initiate-Model-Development.png)
 
### 1.1 Type of model development activity?
When planning new development, the type of development activity and process will impact the setup required.
Development in which a formal project is established (e.g. new standard, revision of existing standard, new version of an existing standard) results in:
* Creation of a new model package within the harmonized model to accept the models and which must be maintained with the associated standard document
* Setup within the new model package depending on whether the development is new or revision (i.e. for revisions, the new package is pre-populated with a copy of the existing standard)

Ad-hoc maintenance in which a formal project is not established (e.g. minor edits not significantly impacting the models themselves, or significant model updates that will be queued as part of a backlog for inclusion in a future formal update) results in:
* Changes made to the existing model package, but where not all changes may be promoted to the Official version of the Harmonized Model
* No setup within the Harmonized Model since all existing packages will already be available through version control, etc. 

### 1.2 Create new model package in Editorial EA project
If this is a **formal** development activity producing a new standard where one does not exist, a new model package is created in the Editorial version of the Enterprise Architect project. This process sets the destination location for the model package that will be developed by the editing team.

**Important** All development must be contained within the assigned model branch. Developing or revising an existing standard does not imply authority to modify other packages (i.e. as they are linked to other standards). 

### 1.3 Download XMI for package to be edited from version control.
If this is a **formal** development activity amending, correcting, or producing a new version of a standard where one exists, the Editorial version of the XMI file for package to be updated is downloaded from version control. This file will be used as the source for pre-populating the working package with the current Editorial version of the standard. This eliminates the need to duplicate corrections that have already been implemented and not published to the Official version of the package. 

### 1.4 Import Editorial XMI into Editorial EA project as new package (strip GUIDS)
The Editorial version of the XMI for the model package to be updated is imported back into the Editorial EA project as a new package and with GUIDs stripped. GUIDs are globally unique identifiers used to identify and link model elements internally. GUIDs are also used to merge changes into existing elements when importing model packages. By stripping GUIDs, these identifiers will be regenerated with new unique values on import, avoiding any conflicts with existing ones. 

### 1.5 Export new/cloned package from Editorial EA project as XMI
Once the new model package to the edited is created in the Editorial EA project, the package is re-exported as XMI, and will be made available for the editing team to download and use in their work. 

### 1.6 Check-in new Editorial package XMI and updated Editorial EA project into HMMG version control project
The updated Editorial EA project and the new XMI for the model package to be edited are checked into version control, providing the resources that will be used by the project team.
