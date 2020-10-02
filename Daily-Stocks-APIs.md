### APIs for Daily Stocks 

**Create\Update Daily Stocks**

Endpoint: `/daily-stocks`

HTTP Method: POST   

RequestBody
```
{
	"type": "daily-stock",
	"payload": { 
                   "productCode": "",
                   "stockDate": ""
                   "openingStocks": "",
	           "closingStocks": ""
	         }
}
```

If there is stock already with same product on same stockDate then it has update same documents else it has to create.

HTTP code: 200

Response Body
```
{
	"type": "daily-stock",
        "status": "Success",
	"payload": {                  // DailyStock JSON Entity
                   "product": {
                           // Product JSON Entity
                    },
                   "stockDate": ""
                   "openingStocks": "",
	           "closingStocks": "",
                   "totalStocks": "",
                   "createdAt": "",
                   "updatedAt": ""
	}
}
```

**Get All Daily Stocks**

Endpoint: `/daily-stocks`

HTTP Method: GET   

HTTP Code: 200

Response Body
```
{
	"type": "daily-stocks",
        "status": "Success",
	"payload": [
		  {           // DailyStock JSON Entity
                   "product": {
                      // Product JSON Entity
                    },
                   "stockDate": ""
                   "openingStocks": "",
	           "closingStocks": "",
                   "totalStocks": "",
                   "createdAt": "",
                   "updatedAt": ""
	         },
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