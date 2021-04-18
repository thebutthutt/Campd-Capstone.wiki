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
├── config                                   Project Configurations
├── models                                   Database Models
├── node_modules                             Dependency Directory
├── routes                                   API Endpoints 
└── validation                               LDAP/Login Validation

```

## Project/Back-End Root Directory

The root directory has 2 major parts: a client directory, and a server.js file. The server.js file is the backbone of the local server that is run when the application starts. The client directory holds all the front-end UI with react and redux. 
### Project Configurations

### Database Models
#### welp 

### Dependency Directory

### API Endpoints 

### LDAP/Login Validation


## Front-End Directory
The client directory contains all the frontend files which include the server that serves the react components. At the root of the client directory, there is a package.json and package-lock.json which hold all of the dependencies for the frontend portion of the project. There is also a default react app README which can either be updated with frontend information or removed in future projects. 

### Dependency Directory
The node_modelues directory is not included on the GitHub repository because the source code in the packages is system-specific (Linux, Windows, etc..). The directory is created according to the package library included with whatever version of Node the user has when they run the command ```$ npm install```. This project was built with ```node -v v14.16.1``` and ```npm -v 6.14.12```.

### Web Server Root Directory 
React is considered a single-page application. This means that the entire application is downloaded through the first request from the client to the webserver. Any interactions with the frontend after it has been downloaded is through run time, client-side javascript. index.html, the root HTML page where React containers are rendered and updated is found in the public directory. 

### React Directory

### Helper Functions (no components)

### React Components 

### Reducer/Utility Functions

