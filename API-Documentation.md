## API Documentation

**Domain**: hostname

**BaseURL**: `/api/v1`

**API URL** = hostname + BaseURL + API Endpoint

Content-type: application/json

### 1. User Login
 
Endpoint: `/login`
 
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

### 2. Get user details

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

### 4. Add Product to inventory. 

Endpoint: `/products`

HTTP Method: POST   

HTTP Code: 201

RequestBody
```
{
	"type":"product",
	"product":{
		   "id" : 1,
                   "code": "",
                   "name": "",
                   "packaging": {
          
                    },
                   "productType": {
          
                    },
                   "shopCode": "",
                   "createdat": "",
                   "updatedat": ""
	}
}
```


HTTP code: 201

Response Body
```
{
	"type": "product",
        "status": "Success",
	"payload": {           // Product JSON Entity
		   "id" : 1,
                   "code": "",
                   "name": "",
                   "packaging": {   // Package JSON Entity
          
                    },
                   "productType": {   // Product Type JSON Entity
          
                    },
                   "shopCode": "",
                   "createdat": "",
                   "updatedat": ""
	}
}
```

**Error Cases**

Http Code: 409 (When product already exists)

Error Response
```
{
	"type": "error",
        "status": "Failure"
	"payload": {
	      "errorCode": 409
              "errorMessage": "Product already exists in the inventory"
        }
	
}
```

### 5. Get all products 

Endpoint: `/products/`

HTTP Method: GET   

HTTP Code: 200

Response Body
```
{
	"type": "products",
        "status": "Success"
	"payload": [
		{           // Product JSON Entity
		   "id" : 1,
                   "code": "",
                   "name": "",
                   "packaging": {   // Package JSON Entity
          
                    },
                   "productType": {   // Product Type JSON Entity
          
                    },
                   "shopCode": "",
                   "createdat": "",
                   "updatedat": ""
	         }
		 {},
		 {},
		{}
	]
        "page" : 1,   // Paging information, this might not be required as of now
        "size" : 10,
        "lastPage" : true
}
```
**There will be no error case for this API, only generic 500 internal server error can occur**

### 6. Get product details
Endpoint: `/products/<productId>`

HTTP Method: GET   

HTTP Code: 200

```
{
	"type": "product",
        "status" : "Success"
	"payload": {
		   "id" : 1,
                   "code": "",
                   "name": "",
                   "packaging": {
          
                    },
                   "productType": {
          
                    },
                   "shopCode": "",
                   "createdat": "",
                   "updatedat": ""
	}
}
```



### 7. Update product

Endpoint: `/products/<productId>`

HTTP Method: GET   

HTTP Code: 200

```
{
	"type":"product",
	"product": {
                   "name": "",
                   "packaging": {
          
                    },
                   "productType": {
          
                    },
	}
}
```


Response Body:

```
{
	"type":"product",
        "status": "Success"
	"payload":{
		   "id" : 1,
                   "code": "",
                   "name": "",
                   "packaging": {
          
                    },
                   "productType": {
          
                    },
                   "shopCode": "",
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
              "errorMessage": "product dose not exist"
        }
	
}
```

### 8. Delete product

Endpoint: `/products/<productId>`

HTTP Method: GET   

HTTP Code: 200

Response:
```
{
	"type":"product",
        "status": "Success"
	"payload":{
		   "id" : 1,
                   "code": "",
                   "name": "",
                   "packaging": {
          
                    },
                   "productType": {
          
                    },
                   "shopCode": "",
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
              "errorMessage": "product dose not exist"
        }
	
}
```

**Generic Error Cases**

Http Code: 500

Error Response
```
{
	"type": "error",
        "status": "Failure"
	"payload": {
	      "errorCode": 500
              "errorMessage": "Unexpected error occured"
        }
	
}
```