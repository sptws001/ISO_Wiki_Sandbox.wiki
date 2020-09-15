### Harmonized Model resources
The development and maintenance of the Harmonized Model involves the management of a number of technical resources. Though the end product is a model package (e.g. a set of model resources contained within a single branch and maintained in Enterprise Architect), the implementation of version control, governance over individual standards, and even the technical capacity for model users have an impact on suite of technical resources maintained by the Harmonized Model Maintenance Group (HMMG).

### Harmonized Model versions
At any time, there are two versions of the Harmonized Model being actively maintained:
* **Official version** - This the stable version of the Harmonized Model, includes all formally approved changes, and is intended to be used by most users.
* **Editorial version** - This is the development version of the Harmonized Model, including the backlog of changes that have been reviewed and approved in principle by HMMG, but which are significant enough that they must be formally approved through a formal standard revision project. This version of the Harmonized Model is intended to be used by project teams undertaking standard new standard development or standard revision activities.

**Important** When undertaking new standard development or revision, it is important to use resources from the Official version of the Harmonized Model for all dependencies as using the Editorial version of the model for these resources will introduce changes that have not been formally approved.

### Harmonized Model technical resources
In addition to the Official and Editorial versions of the Harmonized Model, the following technical resources are maintained on behalf of the community:
* **Official and Editorial versions of individual model packages in XML Model interchange (XMI) format** - XMI is the interchange format for model packages and is used to populate Enterprise Architect projects, Reusable Asset Services, Sparx Systems ProCloud repository.
* **Official and Editorial versions of the Harmonized Model in Enterprise Architect project format** - These fully populated Enterprise Architect projects are provided for convenience to users, eliminating the need to import multiple XMI files or Reusable Assets into new Enterprise Architect projects for more demanding requirements.
* **Reusable Asset Service (RAS) for individual model packages** - Rusable Assets provide a convenient method for importing model packages into an Enterprise project without having to interact wiith individual XMI files. This option is particularly convenient when using a subset of other standards as dependencies.
* **Sparx Systems ProCloud repository** - Sparx Systems ProCloud serves as the final destination for all Official models maintained by the Harmonized Model Maintenance Group. The environment also provides a convenient method for working on model packages without having to import XMI files or Reusable Assets.

**Important** Although some project teams are able to undertake all development in ProCloud, testing has shown that outside North America, performance issues prevent many users effectively working in this environment. Hence, working in standalone Enterprise Architect projects and XMI files for model exchange and version control is the method employed by most project teams.
