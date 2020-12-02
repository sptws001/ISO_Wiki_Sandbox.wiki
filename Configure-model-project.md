# 2.0 Configure model project and version control project
Configuration of the model project and version control project focuses on setup of the working environment for the project (editing) team. This work includes obtaining the correct working versions of model assets from the Editorial and Official repositories (GitHub, ProCloud), and that version control is configured prior to the start of editing. This process is relevant to both project teams and the Harmonized Model Maintenance Group.

This process outlines the critical steps required for model project setup by the project team.

![Figure - Configure model project and version control project](https://github.com/sptws001/ISO_Wiki_Sandbox/blob/master/WikiIllustrations/ModelDevelopmentWorkflow/HM-Configure-Model-Project.png)

## 2.1 Create new ("local") version control project
When a project team undertakes the development or revision of a model package, it is recommended that a new version control project be created. Any version control system may be used, though Git is currently used by the Harmonized Model Maintenance Group for managing the Editorial and Official versions of the Harmonized Model.

For more information, please refer to [Version control and Enterprise Architect](https://github.com/sptws001/ISO_Wiki_Sandbox/wiki/Version-control-and-Enterprise-Architect)

## 2.2 Create new EA project
There are currently several options for setting the starting Enterprise Architect project for the project team:
* Create a new Enterprise Architect project - This is the preferred option and is assumed for the remainder of this process. The result is cleaner than managing Enterprise Architect projects having a significant amount of unused content. 
* Connect to the model package that will be developed by the project team in Sparx Systems ProCloud - This option is highly desirable but is not an option for many project teams due to performance over the internet. When this option is used, the ProCloud acts as the Enterprise Architect project and all steps related to use of XMI import of the model pages for version control purposes still stands.
* Download the Official EA Harmonized Model project from version control - This option is useful in cases where there are many dependencies with the model package to be developed. However, this option potentially creates more work during version control if the project team is implementing version control over the Enterprise Architect project and XMI exports of the model package being developed.
* Download the Editorial EA Harmonized Model project from version control - This option is not recommended as this project would include backlog changes for other standards that have not been approved or implemented in the Official version of the Harmonized Model, creating a risk of the project team making design decisions that are invalid. 

## 2.3 Import required (dependent) Reusable Assets (via Reusable Asset Service) from ProCloud into the new EA project
Reusable Assets can be imported into the working Enterprise Architect project at any time through the development process. It is recommended that where possible, all dependencies be imported prior to starting development.

Please refer to the Harmonized Model resources page for information on all technical resources and how to access them.

## 2.4 Download and import 'Editorial' XMI for model package to be edited into EA project
The Editorial version of the model package to be edited, created previously under process "1.0 Initiate model development or maintenance", should be downloaded and imported into the Enterprise Architect project to initialize the model package for the project team. 

## 2.5 Add EA project to local version control
Once the Enterprise Architect project to be worked on by the project team is initialized, it can optionally be added to version control.

**Important** Great care must be taken when undertaking collaborative development on a model package and including the Enterprise Architect as a team resource. As a binary file, when an Enterprise Architect project is merged into the master branch, it overwrites the existing project file. There is no intelligence at the model branch level. Although doing this can be useful for individual modelers working in their own model branch to organize their work, the process becomes more complex when merging into the master branch. 

## 2.6 Export XMI for model package to be edited and add to local version control
Before undertaking any development activity, the XMI for the model package to be developed should be exported and added to version control. 

## 2.7 Check-in local version control project (create 'local master')
Once all project artifacts are checked into the version control project, the project should then be checked in to create the starting master branch. Once completed, the project is ready for use.
