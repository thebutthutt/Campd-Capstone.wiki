# Project File Structure

```
Campd-Capstone                              
.                                            Project Root Directory
├── build
├── client                                   Front-End Directory
│   ├── node_modules                         Dependency Directory
│   ├── public                               Web Server Root Directory
│   └── src                                  React Directory
│       ├── actions                          
│       ├── components                        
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
│       └── utils
├── config
├── models
├── node_modules
├── routes
│   └── endpoints
└── validation

```

## Project Root Directory

The root directory has 2 major parts: a client directory, and a server.js file. The server.js file is the backbone of the local server that is run when the application starts. The client directory holds all the front-end UI with react and redux. 



