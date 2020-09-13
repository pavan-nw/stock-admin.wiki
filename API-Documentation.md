## API Documentation

**Domain**: <host-name> 

**BaseURL**: `/api/v1`

**API URL** = <host-name> + BaseURL + API Endpoint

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
	"payload": {                   // This JSON is exact same thing as Error JAVA Entity, this simplifies our code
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
	"payload" : {         // This JSON is exact same thing as User JAVA Entity, this simplifies our code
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
	"type":"error",
        "status":404
	"payload": {
	      "errorCode": 404
              "errorMessage": "User dose not exist"
        }
	
}
```

### 4. Add Product to inventory. 

Endpoint: /products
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


Http response code: 201
Response Body
```
{
	"type":"product",
	"message": "Adding product to inventory is successful", // This message can be given by UI instead from the REST. So that we can resuse this
	"product":{
			"type","product",
			"id", "productId",
			"name":"productName",
			"packaging": {
			 "id": id,
			 "unit": "unit"
			},
			"productType":{
			"id":id,
			"type"/"name":"productName"
			}
	}
}
```

Error Code
  a. When product already exists
  Http error code: 409, conflict
  Error response:
```
  {
	"type":"error",
	"id": 3001,
	"message": "Product already exists in the inventory" // We can provide provision to update the product in this case	
 }
```

### 5. Get all products 
Endpoint: /products/
(If we consider 'add product' URL, there also it is /products but we are adding individual products. We should conclude on this)


GET   
Content-type: application/json
Http response code: 200 OK

Response Body
```
{
	"type": "products",
	list: [
		{
			"type":"product",
			"message": "Adding product to inventory is successful",  // Reuse of product 
				"product":{
						"type","product",
						"id", "productId",
						"name":"productName",
						"packaging": {
						 "id": id,
						 "unit": "unit"
						},
						"productType":{
						"id":id,
						"type"/"name":"productName"
						}
				}
			},
			{},
			{},
			{}

	]
	
}
```

Error Cases.
Http Code: 404
Error Response
```
{
	"type":"error",
	"id": 3001,
	"message": "product Doesn't exist"
	
}
```

### 6. Get product details
Endpoint: /products/<productId>
GET   
Content-type: application/json
Http response code: 200 OK
```
{
	"type":"product",
	"product":{
				"type","product",
				"id", "productId",
				"name":"productName",
				"packaging": {
				 "id": id,
				 "unit": "unit"
				},
				"productType":{
				"id":id,
				"type"/"name":"productName"
				}
		}
	}
```

### 7. Update product

Endpoint: /products/<productId>
PUT   
Content-type: application/json
Http response code: 200 OK
```
{
	"type":"product",
	"product":{
				"type","product",
				"name":"productName",
				"packaging": {
				 "id": id,
				 "unit": "unit"
				},
				"productType":{
				"id":id,
				"type"/"name":"productName"
				}
		}
}
```
Response:
```
{
	"type":"product",
	"product":{
				"type","product",
				"id", "productId",
				"name":"productName",
				"packaging": {
				 "id": id,
				 "unit": "unit"
				},
				"productType":{
				"id":id,
				"type"/"name":"productName"
				}
		}
	}
```
Http Code: 404
Error Response
```
{
	"type":"error",
	"id": 3001,
	"message": "product Doesn't exist"
	
}
```

### 8. Delete product
Endpoint: /products/< productId >
DELETE   
Content-type: application/json
Http response code: 200 OK
```

```
Response:
Http Code: 200 OK.

Error Cases
Http Code: 404
Error Response
```
{
	"type":"error",
	"id": 3001,
	"message": "product Doesn't exist"
	
}
```