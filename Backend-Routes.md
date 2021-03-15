## HTML
```GET /  StaticPagesController#root```

## API Endpoints

### Users
* ```GET /api/users```  -  Gets all of the users in the db---
* ```POST /api/users ``` - Sign Up
### Session
* ```POST /api/session``` - Login
* ```DELETE /api/session  ``` - Logout
### Songs
* ```GET /api/songs``` -  Get the songs for a user in the profile page or in an album
* ```DELETE /api/songs/:id``` - Delete the song

### Comments
* ```GET /api/comments```  - Retrieve the comments of a song for the song page
* ``` POST /api/comments``` - Post the comment on the song page
* ```DELETE /api/comments/:id``` - Delete the comment





### Albums
```GET /api/albums```  - retrieve the albums of the user in the user Profile Page.

