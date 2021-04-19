# GET requests

#### `/projects/`

Get all existing projects, sorted by creation date descending
| Request Body | Response Body |
| ------------- | ------------- |
| `null` | JSON array of project documents (format specified in [projects](https://github.com/banana-pudding/Campd-Capstone/wiki/Project-Database-Schema) database schema) |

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
| Body document must match the [projects](https://github.com/banana-pudding/Campd-Capstone/wiki/Project-Database-Schema) database schema. Not all fields are required. <br>Required fields:<br> <ul><li>name</li><li>owner</li><li>ownerID</li><li>contactInfo</li><li>statuses*</li><li>description</li></ul>*Exactly onew of the 5 mutually exclusive statuses (detailed in the [projects](https://github.com/banana-pudding/Campd-Capstone/wiki/Project-Database-Schema) database schema) must be true | JSON object of the newly submitted project |

---

#### `/projects/edit`

Apply changes to one project matching an `_id`. All changes overwrite existing data!

| Required Permissions                                                          | Request Body                                                                                                                                                                                                                                     | Response Body |
| ----------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------- |
| User must own the project or be a site adminiatrator to edit others' projects | <pre>{<br> "projectID": "asd873ydqox83eyeoq",<br> "changes": \<ProjectDocument><br>}</pre>Value for `changes` should match the format detailed in the [projects](https://github.com/banana-pudding/Campd-Capstone/wiki/Project-Database-Schema) database schema. `_id` field is not permitted. All other fields are optional. | 200 if okay   |

---

#### `/projects/batchEdit`

Add/remove tags and change the status of multiple projects at once.

| Required Permissions                                                          | Request Body                                                                                                                                                                                                                                                                             | Response Body |
| ----------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------- |
| User must own the project or be a site adminiatrator to edit others' projects | <pre>{<br> "projectID": "asd873ydqox83eyeoq",<br> "newTags": ["tag", ...],<br> "removeTags": ["tag", ...],<br> "newStatus": \<StatusesObject><br>}</pre>StatusesObject must match the [projects](https://github.com/banana-pudding/Campd-Capstone/wiki/Project-Database-Schema) database schema field. Exactly one of the 5 mutually exclusive statuses must be true. | 200 if okay   |

---

#### `/projects/review`

Mark one or many projects as approved by an administrator. Rejecting a project does NOT delete the project. Rejecting an unaccepted project makes no change.a1

| Required Permissions                                            | Request Body                                                                                         | Response Body |
| --------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------- | ------------- |
| User must be a site administrator to approve or reject projects | <pre>{<br> "projectID": "asd873" OR ["9qxeeq9", ...],<br> "action": "approve" OR "reject"<br>}</pre> | 200 if okay   |