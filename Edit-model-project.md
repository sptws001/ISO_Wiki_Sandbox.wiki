## 3.0 Edit model project
The model editing process consists of the development or maintenance that would be undertaken either by individual project teams or by HMMG, along with the associated version control through the development cycle.

This process outlines the core activities related to project version control through the development process as opposed to the detailed model editing tasks. For more complex version control scenarios, please refer to the Git documentation site for additional resources and examples.

![Figure - Edit model project](https://github.com/sptws001/ISO_Wiki_Sandbox/blob/master/WikiIllustrations/ModelDevelopmentWorkflow/HM-Edit-Model-Project.png)

### 3.1 Create branch in version control project
Once the project team's version control project is initialized, development is initiated by team members. The first step is the create a branch to manage development that is in-progress. This allows the individual editors to manage their own work, track the changes they are making, and rollback changes should any errors occur during development. 

### 3.2 Edit model package in Enterprise Architect
All model package development is completed using Enterprise Architect.

**Reminder** Although including the Enterprise Architect project in the project branch is convenient for developers, it is not possible to merge multiple instances of an Enterprise Architect project together, so following steps regarding the use of XMI files are required. 

### 3.3 Export XMI for check-in
It is recommended that the model package being edited be exported to XMI through the development process so that this may be included in project version control. 

### 3.4 Compare edited model to current branch and create change log
When planning a project check-in, it is important to include a change log for the work completed since the previous commit. Depending on the nature of the check in, this may be a more general list of work completed (e.g. added feature ABC to class model), but when revising an existing standard, it is important to describe major changes.

Although Enterprise Architect provides a basic model comparison function, from a version control perspective it is not particularly useful. This facility provides counts for various types of project entities between two projects but provides no insight into changes made to model content (e.g. names, notes, etc.).

Therefore, for a comprehensive review between two versions of a project, it is recommended that the XMI files for the source and edited model packages be compared and used to itemize changes in the change log. 

### 3.5 Check-in branch
Once the Enterprise Architect project, XMI export for the model package being edited, and change log are assembled, the project branch can be committed, providing a new restorable baseline if needed. 

### 3.6 Development branch editing finalized?
Once the model project is checked in, if further editing will be undertaken, editing can continue, and the same process described previously can be used for further commits. If editing is complete, then the branch is ready to be merged into the project master branch. 

### 3.7 Approve finalized development branch
Before the development branch of the version control project is merged into the project master branch, the following steps are typically undertaken:
* Compare the branch and master XMI files and verify that all branch changes are reflected in the change log
* Verify the nature/validity of each change to ensure errors are not introduced into the master package. If necessary, used the branch Enterprise Architect project as a resource for reviewing the branch changes visually (since reviewing models in XML alone can be very cumbersome depending on the nature of the change).

Since it is not possible to selectively merge individual changes from one XMI file to another in a reliable way, the outcome of the review is a full acceptance of the branch, or a rejection with a list of corrections to make. 

### 3.8 Finalized development branch fully accepted
If the development branch is fully accepted, the merge into the master branch can take place. Otherwise, the editing cycle continues with a list of changes to implement. 

### 3.9 Merge development branch into local master
Once the development branch is fully accepted, it can be merged into the master. 

### 3.10 Submit local master XMI and change log to HMMG for merge to Editorial and Official versions of the Harmonized Model.
Once the project master branch is finalized, the model package is exported to XMI and submitted to HMMG for merge into the Editorial and Official versions of the Harmonized Model.
