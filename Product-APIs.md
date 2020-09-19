### APIs for Products 

**Create Product**

Endpoint: `/products`

HTTP Method: POST   

RequestBody
```
{
	"type":"product",
	"product" : {
                   "name": "",
                   "packaging": "",
                   "productType": {
          
                    },
                   "shopCode": "",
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
                   "packaging": "",
                   "productType": { // Product Type JSON Entity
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

**Get All Product**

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
                   "packaging": "",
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


**Get All Products of A Shop**

Endpoint: `/products/shops/{ShopId}`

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
                   "packaging": "",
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



**Get Product details**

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



**Update Product**

Endpoint: `/products/<productId>`

HTTP Method: PUT   

HTTP Code: 200

```

{
	"type":"product", //Non Editable
	"product" : {
                   "name": "", // Editable
                   "packaging": "", // Editable
                   "productType": {
          
                    }, //Non Editable
                   "shopCode": "", //Non Editable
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

**Delete Product**

Endpoint: `/products/<productId>`

HTTP Method: DELETE   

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