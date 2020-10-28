### API for Users 

**Sign-up**
 
Endpoint: `/users/sign-up`
 
HTTP Method:  `POST` 

Request body
```	
{
    "type": "user",
    "applicationUser": {
        "id":2,
        "username": "<username>",
        "password" : "<password>"
    }
}
```

HTTP Code: 200

Response Body
```
{
    "type": "user",
    "status": "Success",
    "payload": {
        "id": <id>,
        "username": "<userName>"
    }
}
```
    


**Login**
 
Endpoint: `/users/login`
 
HTTP Method:  `POST` 

Request body
```	
{	
   "type": "login"
   "username": "",
   "password": "",
   "shopeCode": "" 
}
```

HTTP Code: 200

Response Body
```
{
	"type": "login",
        "status": "Success"
	"token": "<value>"
}
```
        
**Error Cases**

HTTP Code: 401

Response
```
       {
	"type": "error",
        "status": "Failure"
	"payload": {     // This JSON is exact same thing as Error JAVA Entity, this simplifies our code
              "errorCode": 401
              "errorMessage": "User is not authorized to access this resource"
            }
       }
```

**Get User**

Endpoint: `/users/<userId>`  

HTTP Method: GET   

HTTP Code: 200

Response Body
```
       {
	"type": "user",
	"status": "Success",
	"payload" : {       // This JSON is exact same thing as User JAVA Entity, this simplifies our code
               "id": 2,
	       "username": "user1",
	       "shopCodes": [],
               "createdat": "",
               "updatedat": ""
       }
}
```

**Error Cases**

Http Code: 404

Error Response
```
{
	"type": "error",
        "status": "Failure"
	"payload": {
	      "errorCode": 404
              "errorMessage": "User dose not exist"
        }
	
}
```