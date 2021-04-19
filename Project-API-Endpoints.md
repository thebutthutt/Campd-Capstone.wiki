# GET requests

#### `/projects/`

Get all existing projects, sorted by creation date descending
| Request Body | Response Body |
| ------------- | ------------- |
| `null` | JSON array of project documents (format specified in [projects]() database schema) |

---

#### `/projects/bystatus`

**UNUSED**
Filtering happens on the frontend. Feel free to delete

---

#### `/projects/bytags`

**UNUSED**
Filtering happens on the frontend. Feel free to delete

---

#### `/projects/owner/:euid`

**UNUSED**
Filtering happens on the frontend. Feel free to delete

---

#### `/projects/projects/:name`

**UNSURE**
Written by previous group, but we don't know if this API call is ever used?

---

#### `/projects/delete/:id`

Delete one project from the database with a matching `_id`
| Query Params | Response Body |
| ------------- | ------------- |
| `?id=<database ID>` | JSON object containing only the requested `_id` |

# POST requests

#### `/projects/add`

Add a new project to the database

| Request Body                                                                                                                                                                                                                                                                                                                                  | Response Body                              |
| --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------ |
| Body document must match the [projects]() database schema. Not all fields are required. <br>Required fields:<br> <ul><li>name</li><li>owner</li><li>ownerID</li><li>contactInfo</li><li>statuses*</li><li>description</li></ul>*Exactly onew of the 5 mutually exclusive statuses (detailed in the [projects]() database schema) must be true | JSON object of the newly submitted project |

---

#### `/projects/edit`

---

#### `/projects/batchEdit`

---

#### `/projects/review`

---

#### `/projects/isOwner`


# Get projects by owner EUID
## `/projects/owner/abc1234` GET
Gets all projects owned by the specified EUID person. 
### Request
```
none
```
### Returns
Returns 400 if no such user or if user owns no projects.
200 on success with the following structure:
```
[
    {ProjectObject},
    {ProjectObject}
]
```

# Checks if project owner matches the user who makes a request 
## `/projects/isOwner` POST
Gets all projects owned by the specified EUID person. 
### Request
```
{
    "projectID": "5edd6a30aad3ba895ca557d1"
}
```
### Returns
Returns 400 if no such project.
200 if project exists and boolean that indicates:
```
[
    true OR false // depending if request.user == project owner
]
```


# batch edit multiple projects
## `/projects/batchEdit` POST
_Auth headers required_
Allows for batch editing on one or more projects. 
### Request body
```
{
    "projectID": "5edd6a30aad3ba895ca557d1" OR ["5edd6a30aad3ba895ca557d1", ...]
    "newTags": ["another", "onemore"],
    "removeTags": ["lol"],
    "newStatus": {
        "isRecruiting": true,
        "isActive": false,
        ...
    }
}
```

# Remove tags from a project
## `/projects/addtags` POST
_Auth headers required_
Removes tags from an existing project if they exist. 
### Request body
```
{
    "projectID": "5edd6a30aad3ba895ca557d1" OR ["5edd6a30aad3ba895ca557d1", ...]
    "tags": ["another", "onemore"]
}
```

### Returns
Returns 400 if project or user not found, 500 if server error, and 200 if successful

# Edit an existing project
## `/projects/edit` POST
_Auth headers required_
Replaces specified fields in the existing project(s). All fields specified will **overwrite** the existing data in the document (this means existing tags will be deleted if new tags are specified here). All fields omitted from the request body will remain unchanged in the database
### Request body
```
{
    "projectID": "5edd6a30aad3ba895ca557d1" OR ["5edd6a30aad3ba895ca557d1", ...]
    "changes": {
        "field":"value",
        "field":"value",
        ...
    }
}
```
### Returns
Returns 400 if project or user not found, 500 if server error, and 200 if successful

# Change the status to multiple projects 
## `/projects/updateStatus` POST
_Auth headers required_
Changes the status of existing projects. 
### Request body
```
{
    "projectID": "5edd6a30aad3ba895ca557d1" OR ["5edd6a30aad3ba895ca557d1", ...]
    "status": {
       "isNew": false,
       "isActive": true,
       "isRecruiting": true
       ...
    }
}
```
### Returns
Returns 400 if project or user not found, 500 if server error, and 200 if successful