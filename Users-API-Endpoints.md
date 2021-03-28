# Promote or demote user to/from admin
## `/users/changeadmin` POST
Changes the admin status of the requested user, requires admin status 
### Request
```
{
    ---
    "userID": "asdkaujdbakjwd",
              OR
    "userEUID":"hcf0018",
    ---
    "action": "promote" OR "demote"
}
```
### Returns
Returns 402 "User is not an admin" if the requesting user is not an admin
400 "Action must be either 'promote' or 'demote'" if the action is invalid
200 on success