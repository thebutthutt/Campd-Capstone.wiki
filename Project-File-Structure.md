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
The client directory contains all the frontend files. This includes the server which serves the react components.

### Dependency Directory

### Web Server Root Directory 

### React Directory

### Helper Functions (no components)

### React Components 

### Reducer/Utility Functions

