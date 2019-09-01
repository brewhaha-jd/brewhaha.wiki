# Auth
These routes do not require authentication
### Create User
   `POST localhost:3000/api/user`
   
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
 




[Link to sample API requests in Postman]: https://www.getpostman.com/collections/1529c1cf1f37a266c471