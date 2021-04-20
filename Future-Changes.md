***
There are some features in this project that need to be changed or updated.  They will be listed here, and many areas of the code will have a comment with "TODO" next to a section that should be changed/implemented at a future point.

***
1. Currently redux is used to maintain the projects, including API calls related to many of the project pages.  Projects should not be maintained as part of the global state, but should be retrieved only on certain pages and then refreshed after a change is made.  Redux should only be used for maintaining user auth since that is used throughout every page of the project.

2. When a user is entering a picture to create a project or edit a project the request to save/delete/update the photo is done whenever a user enters a file.  This should be changed to only happen when the user hits the "submit" button, because an image may be unnecessarily deleted for a project.

3. On the admin page there is a number that is displayed to pending projects to show how many are pending.  This functionality is a bit buggy due to the projects being stored in redux.  Number 1 above should be implemented, then instead of having to wait for the props projects to change you can simply loop through the projects to get this number after they are retrieved with an API call.

4. In the "AllUsers.jsx" file (the component where an admin can promote/demote other admin users), a user should not be able to demote themselves from an admin position.  As it currently is a user may accidentally remove admin status from all users which will only be able to be fixed by going into the server and manually editing the mongoDB.  So the component should not display a user's own name, and the backend should also perform a check to make sure the user being demoted is not the person who is auth'd for the request.

5. There are 3 TODO's in ProfileListing.jsx.  One is to confirm with Dr. Albert whether a user should be able to delete their own project.  If not the delete button must be removed.  The 2nd TODO is to remove userGuide, developerGuide, installationGuide from the project schema in this component.  These are deprecated parts of the project.  The last TODO is to update the statuses of the project schema to conform with the new statuses.  The new statuses correspond to the project.statuses part of the object that is a list of key value pairs representing each of the statuses.

6. The ViewAProfileProject component is ugly in the way it shows a project.  This should be updated to conform to the new project schema and show all of the information of the project including its photo, description, status, tags, etc.

7. ViewProfileListing is also ugly and uses an old view of the projects (same as 6 above).  In fact this view is embedded in the ViewAProfileProject.  This is a bit complicated and may be reduced to a single component.

8. ViewListing is also ugly and needs its view updated like number 7 above.

9. Not all the components are made with responsive web design.  They should all be updated to be responsive according to how the user is viewing the project (mobile, medium desktop, large desktop, etc.)

10. The project is currently being run on a server without a domain name.  It is using the machines IP address, so the server administrator needs to be contacted to get a good domain name for the website.