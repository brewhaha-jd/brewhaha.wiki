# Auth
These routes do not require authentication
### Create User
   `POST localhost:3000/api/auth/createUser`
   
   Body:

    {
    	"username" : "nick",
    	"name" : {
    		"firstName" : "nick",
    		"lastName" : "hutchinson"
    	},
    	"email" : "nickhutchinson@you.com",
    	"breweryManager" : {
    		"isManager" : "false",
    		"brewery" : ""
    	},
    	"location" : "Atlanta",
        "password" : "123456"
    }
   
   Returns: 201   
   `/api/user/5d64b333e4830f681c70543a`  
   This is a reference link to the created resource

### Login
   `POST localhost:3000/api/auth/login`
   
   Body:

    {
        "username" : "nick",  
        "password" : "123456"
    }
   Returns 200:

    {
        "token" : "veryLongStringHere",  
        "refreshToken" : "PrettyLongStringHere",   
        "userId" : "5d65532b1e38ad6c778563e7"  
    }
   These tokens are used for authentication


### Token
   `POST localhost:3000/api/auth/token`
   
   Body:

    {
        "refreshToken" : "PrettyLongTokenHere",  
        "username" : "hutch"  
    }
   Returns 202:  
    `NewVeryLongTokenHere`  
   These tokens are used for authentication


### Logout
   `POST localhost:3000/api/auth/logout`
   
   Body:

    {
        "userId" : "5d65532b1e38ad6c778563e7"   
    }
   Returns 204   


 




[Link to sample API requests in Postman]: https://www.getpostman.com/collections/1529c1cf1f37a266c471