# Users
### Get All Users
`GET localhost:3000/api/user`

Returns: 200

     [
         {
             "name": {
                 "firstName": "nick",
                 "lastName": "hutchinson"
             },
             "breweryManager": {
                 "isManager": false,
                 "brewery": ""
             },
             "_id": "5d64add7143f92681050204a",
             "username": "hutch",
             "email": "nickhutchinson@me.com",
             "location": "Atlanta",
             "__v": 0
         },
         {
             "name": {
                 "firstName": "nick",
                 "lastName": "hutchinson"
             },
             "breweryManager": {
                 "isManager": false,
                 "brewery": ""
             },
             "_id": "5d64b333e4830f681c70543a",
             "username": "nick",
             "email": "nickhutchinson@you.com",
             "location": "Atlanta",
             "__v": 0
         }
     ]

 ### Get User
 `GET localhost:3000/api/user/<_id>`
 
 Returns: 200

    {
      "name": {
          "firstName": "nick",
          "lastName": "hutchinson"
      },
      "breweryManager": {
          "isManager": false,
          "brewery": ""
      },
      "_id": "5d64add7143f92681050204a",
      "username": "hutch",
      "email": "nickhutchinson@me.com",
      "location": "Atlanta",
      "__v": 0
    }

  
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