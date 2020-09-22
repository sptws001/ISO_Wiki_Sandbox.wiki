## Version control

Version control encompasses the practices necessary to manage various versions of a resource throughout its lifecycle. Although version control is typically attributed to software development, these practices go beyond software and are commonly applied to documents, data, and so on.

A modern version control system (VCS) provides a system to facilitate distributed and parallel collaboration through support for reviewing and merging of changes supplied by multiple contributors, while also maintaining a history of applied changes. Such systems provide complex capabilities related to reviewing and merging changes to the same resources by multiple editors. The full history of projects and resources are maintained, allowing for changes and can be reverted if required.

Enterprise Architect supports version control at multiple levels, ranging from internal versioning of packages and contained models, elements, etc., along with project version control through external version control systems such as [Subversion (SVN)](https://en.wikipedia.org/wiki/Apache_Subversion).

Previously, SVN was used as the version control system for maintenance and access to the Harmonized Model. However, with the rise of [GitHub](https://github.com/) for repository hosting, the Harmonized Model was migrated from SVN and [Git](https://en.wikipedia.org/wiki/Git) is now used for full version control. Although SVN may be used internally by project teams, this focus of this wiki is on use of Git for project version control.

All changes to the official versions of the Harmonized Model available from GitHub and Sparx Systems ProCloud are managed through formal version control by the Harmonized Model Maintenance Group. Though not mandatory, it is recommended that project teams consider the use of version control through the standard development process.

### Git 

Reference documentation and related resources for Git are available [online](https://git-scm.com/doc). This documentation covers basic to advanced concepts, including many version control use cases. The [model development workflow](Model-development-workflow) section of this wiki provides an overview of a typical standard developmetn process with version control steps.

### Git client software

Command line and GUI clients can be downloaded from https://git-scm.com/downloads. 

Additional Git clients are listed on https://git-scm.com/downloads/guis, and other tools, such as [Visual Studio (all editions)](https://visualstudio.microsoft.com/) can be extended to support Git as well.

### Git and Enterprise Architect

> Unlike SVN, there is currently no seamless integration between Enterprise Architect and Git. Although XMI model exchange continues to be a critical component of Harmonized Model maintenance, with Git, all version control is external to Enterprise Architect (version control of Enterprise Architect project files and published XMI files individual packages) and follows typical Git version control processes.

### The Harmonized model in GitHub

A working client (UML editor) for the Harmonized Model repository has 3 components involved, as follows:
* The Git Server, in this case, GitHub.
* An Git Client on the editor's machine.
* A working copy of Enterprise Architect 

The Git Server maintains an organized structure of text files. For the Harmonized model, this includes:
* One package for each ISO number containing all dated versions
* One package per document per edition of a standard
* Official and Editorial Enterprise Architect projects

See also this article: [Structure of the Harmonized Model](https://github.com/ISO-TC211/HMMG/wiki/Structure-of-the-Harmonized-Model).

The Git client and server handle the movement of project files. All interactions by the editors with the model should be through the EA application and not any other direct application. 

The final working state of these three software components and the repository is:

        Repository ↔ Server ↔ Client (local XMI copy) ↔ EA (file)

> At any given time, there are 3 copies of the current data, the official files in the repository (with backups), a local copy of the most recent files synchronized by the client, and the current working copy in the EA editor's file.
