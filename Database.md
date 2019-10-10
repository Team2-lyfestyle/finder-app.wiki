# Firebase
Firebase will the the tool used for the database. Inside Firebase, we will be using Cloud Firestore.

## Data
Firebase uses NoSQL so the data will be stored in JSON format. 
The data that will be stored is still TBD. However, all data will be stored in the DB. The only thing stored locally will be Chat messages and Authentication tokens.

(NOTE: Row 20, 24 peer review sheet)

## Structure
Finder
 - Organization
     - :orgname
         - Info
         - User
             - :username
                 - name
                 - last
                 - Birthday
                 - email
                 - password
                 - description
                 - picture (ref to folder on firebase Storage with :username)
                 - Friend
                     - list of refs to :username
                 - Intrests
                     - list of key value pair
