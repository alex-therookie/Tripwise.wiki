## Database Schema

![database-diagram](https://i.imgur.com/d68AqSX.png)
NOTE: userIdOne will be the user adding  the friend, while userIdTwo will be the target user

## Backend Routes

### Users  
`GET /api/users/`  
* Returns information of all users
  
`GET /api/users/:id`
* Returns information of one user

### Authentication  
`GET /api/auth/`
* Authenticates a user  

`POST /api/auth/signup` 
* Creates a new user and logs in  

`POST /api/auth/login`
* Logs in a user  

`GET /api/auth/logout`
* Logs out a user

### Trips  
`GET /api/trips/`
* Returns all trips that user belongs to  

`POST /api/trips/`
* Creates a new trip  

`GET /api/trips/:id`
* Returns information of a trip  

`PUT /api/trips/:id`
* Edits the information of a trip  

### Expenses   
`POST /api/expense/`
* Creates a new expense  

`PUT /api/expense/:id`
* Edits the information of an expense  

`GET /api/expense/:id`
* Returns information of an expense  

`DELETE /api/expense/:id`
* Removes expense from the database  


### Comments  
`POST /api/comment/`
* Creates a new comment  

`DELETE /api/comment/:id`
* Removes comment from the database  

### Friends
`POST /api/friend/:id` 
* Adds a a user as a friend 

`GET /api/friend/:id`
* Returns profile and expense/balance information of that friend
