## Descrition
The backend part of this application will be a REST API that will communicate with the Database. The API will handle authentication, authorization, validation, and queries to the DB.
## Tools/Technologies 
* Express
* Firebase Hosting and Funtions

## Programming Languages
* NodeJs

## Fundamental Features
**ID: FR1** <br/>
TITLE: Authentication <br/>
DESC: Whenever a user tries to login into the app the API will authenticate the user using the firebase authentication system. <br/>
DEP: NONE <br/>

**ID: FR2** <br/>
TITLE: Authorization <br/>
DESC: Given the user is authenticated, the API will check what types of permissions the user has. For example, if the user is the admin of a group, he is authorized to remove users from it or delete the group. <br/>
DEP: FR1 <br/>

**ID: FR3** <br/>
TITLE: Validation <br/>
DESC: Given the user is authenticated and authorized, whenever the user makes a request to the API, it will validate the parameters sent in the request to assure that the data is in the correct format.<br/>
DEP: FR1 & FR2 <br/>

**ID: FR4** <br/>
TITLE: Endpoints <br/>
DESC: The API will have endpoints for a variety of different queries. Mainly, there will be CRUD endpoints for each "Table" in the database, but there will be others for more specific queries. All calls to the database will be done using these endpoints for security purposes.  <br/>
DEP: NONE <br/>
