## API Documentation

**Domain**: < domain > 

**BaseURL**: /api/v1

**API URL**= < Domain > + BaseURL + API Endpoint

### 1. User Login
 
Endpoint: /login  
POST  /login 

Content-type: application/json



Request body
```	
{	
   "type":"login"
   "username":"",
   "password":"",
   "shopeCode":"" 
}
```

Response Body
```
{
	"type":"login",
	"id": 2,
	"message": "Welcome to Dashboard"/ "Login Successul",
	"token":"<value>" // Do we need this??
}
```
        
Error Cases
Http Code: 401
Response
```
       {
	"type":"error",
	"id": 2001,
	"message": "Incorrect username or password"
       }
```

### 2. Get user details

Endpoint: /users/<userId>  
GET   
Content-type: application/json
Http-Code: 200 OK
Response Body
```
       {
	"type":"userDetails",
	"id": 2,
	"Email":"EmailId",
	"ShopCode": "" 
       }
```

Error Cases
Http Code: 401
Error Response
```
{
	"type":"error",
	"id": 3001,
	"message": "User Doesn't exist"
	
}
```

### 4. Add Product to inventory. 
//Should we provide a list?

Endpoint: /products
POST   
Content-type: application/json

RequestBody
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