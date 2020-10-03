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

With Filters: `/daily-stocks?productCode=1&packaging=1kg&stockDate=03-10-2020`

With Start Date and End Date Filters: `/daily-stocks?productCode=1&packaging=1kg&startDate=02-10-2020&endDate=03-10-2020`

All query params are optional, and when `stockDate` is provided then `startDate` and `endDate` are ignored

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