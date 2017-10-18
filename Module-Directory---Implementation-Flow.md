# Implementation Flow
### 1.0 Login (Developer, Admin)

![mock login button place](https://preview.ibb.co/nk111R/login.png)

**1.1 A user can login using GitHub**
* Login button on the playframework.com to log into the account. 
* User uses his github account to login.
* On success login, user will be directed to his profile page.

> Github username is added to the local database at user’s first login.

> Default user type is non-admin user

***

### 2.0 Profile Page (Developer, Admin)

![profile screen](https://preview.ibb.co/fBjcam/2017_10_10.png)

**2.1 A module developer can submit a new module for approval**
* Click “Submit a New Module” button
* Redirects to submission page
* Enter module information (module name, version, repository url, description , installation instructions, author name, author url, organization, dependencies) 
* Upload the module (optional if there’s any other way of installation is mentioned)
* Submit the module for approval

**2.2 A module developer can view all modules belong to him**
* List of modules submitted by the developer and list of modules shared with the developer is listed along with the status of the module
* Module has 3 status (approved/not approved/rejected)
* Filter modules on status
* Clicking each module directs to the module dashboard

***

### 3.0 Module Dashboard (Developer, Admin)

![module dashboard](https://preview.ibb.co/kOJEMR/Module_Dashboard.png)

**3.1 A module developer can edit approved modules**
* A module developer can specify the name, description, author, GitHub repo, ivy organization/artifactId and required resolvers for a module

**3.2 A module developer can see a list of versions of the module**

**3.3 A module developer can submit a new version of the module**
* Click “Submit a New Version” button
* Upload the version
* Mark compatible play versions
* Upload the module

**3.4 A module developer can edit a version**
* Same view as submitting a new version, but inputs are filled with existing values.

**3.5 A module developer can delete a version.**

**3.6 A module developer can add github logins to be able to edit the modules**
* Input for adding collaborator’s github username and submit 

***

### 4.0 Module Browse Page (End User)
**4.1 An end user can browse modules**
* Modules are listed in alphabetical order 
* Support pagination

**4.2 An end user can search for modules**
* Input box to search for a module
* Modules are listed in alphabetical order
* Support pagination

***
### 5.0 Module Page (End User)
**5.1 An end user can view a module, the current version, and its version history**
* Module’s information along with download button for each version (similar to the existing 1.x module directory’s module page)



***

# Recording Users and Module Information

Existing mysql database can be used.
In the current implementation for 1.x module directory, there are 2 tables for a Module (Module table) and for each module version (ModuleRelease table).
For 2.x module directory, We have to create separate tables for Modules, Module versions, Module contributors and Users.

**Sample ERD**

![sample erd](https://preview.ibb.co/buRtgR/erd.png)

We can use the same concept of 1.x module directory to get the **download link** and **documentation link** directory. That is modules are uploaded in a specific format where it can be identified using module name and module version.
