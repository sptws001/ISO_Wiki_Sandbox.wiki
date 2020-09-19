### Harmonized Model access

The Harmonized Model can be accessed through a number of methods. This page is organized the present typical user access methods, followed by those employed by project teams developing and maintaining standards, including the Harmonized Model Maintenance Group (HMMG).

### WebEA access

The Harmonized Model is available for access via web browser (computer, tablet, phone) via [http://iso.sparxcloud.com](http://iso.sparxcloud.com/index.php).
The WebEA Model shows the current model in the cloud repository and will always be up to date.
Registered users can log in and edit the model (*ISO - Full* option), while all users can view the model in read-only (*ISO - read-only* option) mode. 

### Downloading the Enterprise Architect (EA) project

An Enterprise Architect project with a complete copy of the Harmonized Model is available for convenience for users running the full or read-only version of Enterprise Architect.

The **Official** version of the Harmonized Model can be downloaded from [the EA folder on the HMMG GitHub](https://github.com/ISO-TC211/HMMG/tree/master/EA).

The **Editorial** version of the Harmonized Model can also be downloaded from [the Editorial folder on the HMMG GitHub](https://github.com/ISO-TC211/HMMG/tree/master/EditorialVersion).

**Important**
> These projects are updated **periodically**.

### Downloading the XMI packages for individual standards

The Enterprise Architect project available on the HMMG GitHub site is a convenient resource for accessing the full Harmonized Model in a single download. This project is populated by XMI files also used with ProCloud and Reusable Asset Service. XMI files for individual standards can be downloaded from [the XMI folder on the HMMG GitHub](https://github.com/ISO-TC211/HMMG/tree/master/XMI/2.1).

### Reusable Assets

Parts of the model can be imported and reused in other models as Reusable Assets. GUIDs for model elements are maintained from the old Subversion based repository, which means any existing links from local models to elements from the Harmonized Model remain unchanged.

To connect to the asset service please refer to the Enterprise Architect user guide for [Reusable Assets](https://sparxsystems.com/enterprise_architect_user_guide/15.2/model_repository/connect_to_asset_service.html). 

Apply the following parameters for the connection:
* `Name: iso_in_the_cloud`
* `Protocol: http`
* `Server: 104.130.217.178`
* `Port: 804`
* `Model Name: iso`

Select one storage (equivalent to a model package in Enterprise Architect) and import to your model. One storage is created for each main standard number, containing all parts and editions.  

**Important**
> For standards in development, additional packages with only the standard in development may exist prior to final merge into the Official version of the Harmonized Model. These will be periodically updated with new versions through the development cycle.

### Direct access in Enterprise Architect (for editors only)

For direct access in Enterprise Architect: Select to open a cloud connection, and apply the following parameters:

* `Name: iso_in_the_cloud`
* `protocol: http`
* `address: 104.130.217.178`
* `port: 804`
* `Data Source: iso`

Provide the user name and password when prompted. 