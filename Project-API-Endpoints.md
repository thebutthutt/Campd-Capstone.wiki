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