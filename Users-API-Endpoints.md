# GET requests

#### `/users/`

Get all users

| Request Body | Response Body                                                                |
| ------------ | ---------------------------------------------------------------------------- |
| `null`       | JSON array of user documents (format specified in [users]() database schema) |

---

#### `/users/delete/:id`

Delete the local database entry for a user by specifying a database ID to delete

| Query Params        | Response Body              |
| ------------------- | -------------------------- |
| `?id=<Database ID>` | JSON `_id` of deleted user |

---

# POST requests

#### `/users/login-ldap`

| Request Body                                                     | Response Body                  |
| ---------------------------------------------------------------- | ------------------------------ |
| <pre>{<br> "euid": "abc1234"<br> "password": "qwerty"<br>}</pre> | JWT for current logged in user |

---

#### `/users/changeAdmin`

Promote or demote a user to/from site administrator status.

| Required Permissions                                          | Request Body                                                                        | Response Body |
| ------------------------------------------------------------- | ----------------------------------------------------------------------------------- | ------------- |
| User must be a site administrator to promote or demote users. | <pre>{<br> "userID": "8cna90ewudhe",<br> "action": "promote" OR "demote"<br>}</pre> | 200 if okay   |

For more information about authenticating with UNT's LDAP/Active Directory, read [this]() page.

---

#### `/users/add`

**UNUSED**

Deprecated in favor of using LDAP login

---

#### `/users/login`

**UNUSED**

Deprecated in favor of using LDAP login
