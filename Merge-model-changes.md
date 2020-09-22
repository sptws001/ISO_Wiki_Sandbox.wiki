## 4.0 Merge changes into the Official HM
Merging model packages into the Official version of the Harmonized Model is completed by the Harmonized Model Maintenance Group (HMMG). The XMI export of the finalized model package and change log produced by the project team are input to this process.

This process outlines the typical steps required to complete the merge process, highlighting the roles of the Editorial and Official versions of the Harmonized Model.

![Figure - Merge changes into the Official HM](https://github.com/sptws001/ISO_Wiki_Sandbox/blob/master/WikiIllustrations/ModelDevelopmentWorkflow/HM-Merge-Changes-In-Official-HM.png)

### 4.1 Compare local XMI to Editorial master XMI and create change log
The first step of the merge process is to compare the submitted model package XMI file to the XMI file for the model package from the Editorial version of the Harmonized Model. Any major changes not accounted for in the change log should be clarified prior to merging them into the Editorial version of the Harmonized Model. 

### 4.2 Review and verify submitted changes
Each item in the change log is compared to the Editorial version of the Harmonized Model, as well as the supporting standard document, noting any changes that are not approved for implementation. 

### 4.3 Edits required?
If there are changes in the submitted model package that were not approved, these are assembled for return to the project team. If all changes were approved, the merge process continues. 

### 4.4 Provide change requests for implementation
All changes not approved are returned to the project team and the model edit process continues until all issues are addressed. The model package is then resubmitted, and the merge process is restarted.

**Important** The merge process is restarted when the model package is re-submitted to ensure no other unexpected changes have occurred during the editing process. 

### End - Return to 'Edit Model'
 

### 4.5 Merge updated XMI into Editorial EA project
The XMI for updated model package is imported into the Editorial version of the Enterprise Architect project. once complete and verified, the Editorial version of the Enterprise Architect project will contain both updates eligible for publication to the Official version of the Harmonized Model, along with those that will be maintained as a backlog for future development projects. 

### 4.6 Export new/updated Editorial XMIs and EA project, and check into Editorial version control
The XMI file for the model package is then exported from the updated Enterprise Architect project, then checked into version control for the Editorial version of the Harmonized Model.
**Important** The XMI is re-exported from the updated Editorial version of the Enterprise Architect project to ensure the Enterprise Architect model package and XMI are fully in sync, that no unexpected changes have occurred, and that any minor edits implemented by the Harmonized Model Maintenance Group in the Editorial version of the Enterprise Architect project are reflected.. 

### 4.7 Merge new/updated XMI into Official EA project
Once the Editorial version of the Harmonized Model is fully up to date in version control, the XMI for the updated model package is imported into the Official version of the Enterprise Architect project.

**Important** Depending on the nature of the development activity, the import process is selective as ad-hoc maintenance may introduce changes that cannot be implemented in the Official version of the Harmonized Model outside a formal revision project.

### 4.9 Export new/updated Official XMIs and EA project, and check into Official version control
Once updated to the model package in the Official version of the Enterprise Architect project are completed, the XMI for the model package is exported, and both this and the Official version of the Enterprise Architect project are checked into version control for the Official version of the Harmonized Model.

### 4.10 Create/update Reusable Asset Service (RAS) for model package
The Reusable Asset Service (RAS) is created or updated for the model package.

### 4.11 Import RAS service for new/updated model package into ProCloud
Finally, the Reusable Asset Service for the model package is imported into the Sparx Systems ProCloud repository for the Official version of the Harmonized Model.

At this point the process is completed with both the Editorial and Official versions of the Harmonized Model up to date, and all supporting technical resources are in sync for each version of the Harmonized Model.
