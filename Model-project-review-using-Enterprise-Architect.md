### Model project review using Enterprise Architect
The comparison of model projects is a critical step in the version control process and overall model quality management to ensuring errors do not manifest themselves in official standards. The [ISO TC211 UML best practices](https://github.com/ISO-TC211/UML-Best-Practices) wiki provides information on specific quality control checks recommended for all model projects.

Two tools instrumental to model quality management are Enterprise Architect and Git.

### Enterprise Architect model comparison tools and Harmonized Model Maintenance
Enterprise Architect provides tools for use in performing model comparisons prior to merging changes in a target model package. The Enterprise Architect web site includes documentation on ![model quality management](https://sparxsystems.com/enterprise_architect_user_guide/15.2/model_repository/managingmodels.html), and Harmonized Model maintenance employs some of these facilities. It is possible to compare an updated XMI file to it baseline (pre-modified) XMI file or model package in an Enterprise Architect project.
The following types of model comparisons are possible:
* Modification dates and times 
* Model entity (elements, connectors, etc.) properties - name, text attributes, etc.
* Model diagram attributes - size and position of entities on diagrams, etc.

The model comparison tool (see Pubish -> Model Exchange -> Package Control) Enterprise Architect allow one to quickly identify modified model packages and all impacted entities. 

**Important** This tool does not **not** provide a visual tool for comparing model diagrams, so some manual inspection is required for these resources.

Enterprise Architect supports comprehensive management of project baselines (e.g. major and minor versions of the project), which can be useful for projects where history maintenance is critical. This level of live access to historical baselines is not required by the Harmonized Model and creates more overhead in the project repository, but can be reviewed by obtaining XMI files from the GitHub repository.

### Model comparison example
To start, there are always two versions of a model package involved in a model comparison process:
* Baseline - the original version of the model package
* Merge - the updated version of the model package

The baseline version of the model package can either be an XMI file or a model package within an Enterprise Architect project. The merge version of the model package is always an XMI file.

A model comparison can be initiated in Enterprise Architect by selecting a model package in the project browser in Enterprise Architect, and navigating to Publish -> Model Exchange -> Package Control -> Compare Package to XMI.

#TODO continue model review documentation here