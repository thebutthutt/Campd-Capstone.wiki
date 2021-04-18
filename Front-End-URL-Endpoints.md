The following endpoints are the valid endpoints of the project.  This page shows the endpoint, whether it is is protected, what level of protection it has, and what React Component is rendered at this endpoint. The base domain will be left out, but when running locally it will be http://localhost:3000, and the live site is currently http://10.144.192.198. 

All of the React Component file locations are located in the client/src/components folder.

This information can also be found in the App.js file within the client folder.

***
### `/` Landing Page
---
```
  Protected Endpoint:  No
  Authorization Level: None
  Component Rendered:  Landing
  Component File:      LandingPage/Landing
```
***
### `/login` Login Page
---
> Protected Endpoint:  No
> Authorization Level: None
> Component Rendered:  Login
> Component File:      LoginPage/Login

***
### `/viewprofileproject` View a single project from profile page
---
> Protected Endpoint:  Yes
> Authorization Level: User
> Component Rendered:  ViewAProfileProject
> Component File:      ProfilePage/ViewAProfileProjectContainer

***
### `/editprofileproject` Edit a project from profile page
---
> Protected Endpoint:  Yes
> Authorization Level: User
> Component Rendered:  EditAProfileProject
> Component File:      ProfilePage/EditAProfileProjectContainer

***
### `/projects` View a filterable list of all projects
---
> Protected Endpoint:  Yes
> Authorization Level: User
> Component Rendered:  Projects
> Component File:      ProjectsPage/ProjectsRedux
                       Projects Redux is further split into more components, but the
                       base component is found in ProjectsRedux.

***
### `/addproject` Form to submit a new project
---
> Protected Endpoint:  Yes
> Authorization Level: User
> Component Rendered:  AddProject
> Component File:      AddProjectPage/AddProject

***
### `/viewproject` View a single project's information
---
> Protected Endpoint:  Yes
> Authorization Level: User
> Component Rendered:  ViewAProject
> Component File:      ViewProjectPage/ViewAProjectContainer

***
### `/profile` Personal profile page that lists user's information and user's projects
---
> Protected Endpoint:  Yes
> Authorization Level: User
> Component Rendered:  Profile
> Component File:      ProfilePage/Profile

***
### `/admin` Dashboard for admin users
---

***
### 404 Page
---
> Protected Endpoint:  No
> Authorization Level: None
> Component Rendered:  PageNotFound404
> Component File:      PageNotFound404/PageNotFound404
                       This component is rendered whenever any other URL is entered.
> Protected Endpoint:  Yes
> Authorization Level: Admin
> Component Rendered:  AdminDashboard
> Component File:      AdminPage/AdminPage