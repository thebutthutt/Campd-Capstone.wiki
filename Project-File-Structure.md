# Project File Structure

```
Campd-Capstone                              
.                                            Project/Back-End Root Directory
├── build
├── client                                   Front-End Directory
│   ├── node_modules                         Dependency Directory
│   ├── public                               Web Server Root Directory
│   └── src                                  React Directory
│       ├── actions                          Helper Functions (no components)
│       ├── components                       React Components 
│       │   ├── AddProjectPage               
│       │   ├── AdminPage                    
│       │   ├── LandingPage                  
│       │   ├── LoginPage
│       │   ├── NavBars
│       │   ├── PageNotFound404
│       │   ├── ProfilePage
│       │   ├── ProjectsPage
│       │   ├── SignupPage
│       │   └── ViewProjectPage
│       ├── reducers                         
│       └── utils                            Utility Functions
├── config                                   Project Configurations (contains passport info)
├── models                                   Database Models
├── node_modules                             NOT INCLUDED in git repo, just the installation folder for npm
├── routes                                   Top level router and auth handler 
│   └── endpoints                            API Endpoint definitions
└── validation                               Helper files for validating user input

```

## Project/Back-End Root Directory

The root directory has 2 major parts: a client directory, and a server.js file. The server.js file is the backbone of the local server that is run when the application starts. The client directory holds all the front-end UI with react and redux. 

### Project Configurations

> keys.js is unused

Passport/LDAP authentication is explained in more detail [here]()

### Database Models

#### Projects

Database model for storing projects. More information [here](https://github.com/banana-pudding/Campd-Capstone/wiki/Project-Database-Schema)

#### Users

Database model for storing user information. More information [here]()

### Routes

- **exportRoutes**
  - Single API route for exporting database as a csv file.  
  - More information [here]()
- **importRoutes**
  - Single API route for importing a csv to the projects database.  
  - More information [here]()
- **uploadRoutes**
  - API routes for uploading files and images to projects.  
  - More information [here]()
- **projectRoutes**
  - API routes for adding, modifying, and deleting projects. Contains the most logic.  
  - More information [here]()
- **userRoutes**
  - API routes for logging in and modifying existing users.  
  - More information [here]()
- **imageRoutes**
  - Single API route for retrieving a file from the backend server.  
  - More information [here]()

## Front-End Directory
The client directory contains all the frontend files which include the server that serves the react components. At the root of the client directory, there is a package.json and package-lock.json which hold all of the dependencies for the frontend portion of the project. There is also a default react app README which can either be updated with frontend information or removed in future projects. 

### Dependency Directory
The node_modelues directory is not included on the GitHub repository because the source code in the packages is system-specific (Linux, Windows, etc..). The directory is created according to the package library included with whatever version of Node the user has when they run the command ```$ npm install```. This project was built with ```node -v v14.16.1``` and ```npm -v 6.14.12```.

### Web Server Root Directory 
React is considered a single-page application. This means that the entire application is downloaded through the first request from the client to the webserver. Any interactions with the frontend after it has been downloaded is through run time, client-side javascript. index.html, the root HTML page where React containers are rendered and updated is found in the public directory. 

### React Directory
The src directory contains all of the react components that are rendered and helper functions for the web application. 

### Helper Functions (no components)
The actions directory contains the files for protecting routes, handling user sessions, and commonly used API calls. 

### React Components 
The components directory contains all of the visual react components that are rendered by the web application. There is a folder for each unique page, containing all react components (.jsx) and their related styles sheets (.scss). 

### Reducer/Utility Functions
Most of the files here are should most likely be moved into the actions directory because they are closely related. The files within this directory handle more authentication and searching functionality.
