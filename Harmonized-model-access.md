### Harmonized Model Access


### WebEA Access
The model is available on [http://iso.sparxcloud.com](http://iso.sparxcloud.com/index.php).
Registered users can log in and edit the model, while all users can view the model in read-only mode. 
The WebEA Model shows the current model in the cloud repository and will always be up to date. 

### Downloading the Enterprise Architect (EA) Project
An Enterprise Architect project with a complete copy of the Harmonized Model is available for download from [the HMMG GitHub](https://github.com/ISO-TC211/HMMG/tree/master/EA). The copy is updated periodically.

### Reusable Assets
Parts of the model can be imported and reused in other models as Reusable Assets. GUIDs for model elements are maintained from the old Subversion based repository, which means any existing links from local models to elements from the Harmonized Model remain unchanged. 
To connect to the asset service: See the user guide for [Reusable Assets](https://sparxsystems.com/enterprise_architect_user_guide/15.0/model_repository/connect_to_asset_service.html). 

Apply the following parameters for the connection:
* `Name: iso_in_the_cloud`
* `Protocol: http`
* `Server: 104.130.217.178`
* `Port: 804`
* `Model Name: iso`

Select one storage and import to your model. One storage is created for each main standard number, containing all parts and editions.  
Important note for standards in development: Additional packages with only the standard in development may exist in addition. These will be periodically updated with new versions.

### Direct Access in Enterprise Architect (for editors only)
For direct access in Enterprise Architect: Select to open a cloud connection, and apply the following parameters:

* `Name: iso_in_the_cloud`
* `protocol: http`
* `address: 104.130.217.178`
* `port: 804`
* `Data Source: iso`

Provide the user name and password when prompted. 