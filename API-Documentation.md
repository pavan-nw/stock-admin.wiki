## API Documentation

**Domain**: hostname

**BaseURL**: `/api/v1`

**API URL** = hostname + BaseURL + API Endpoint

Content-type: application/json

* [User and Login APIs](https://github.com/pavan-nw/stock-admin/wiki/User-APIs)

* [Product APIs](https://github.com/pavan-nw/stock-admin/wiki/Product-APIs)
* [Shop APIs](https://github.com/pavan-nw/stock-admin/wiki/Shops-APIs)
* [Stock APIs](https://github.com/pavan-nw/stock-admin/wiki/Stocks-APIs)


**Generic Response Template**

```
{
	"type": "type of object",
        "status": "Failure\Success"
	"payload": { // JSON of java entity object like product, user etc
	      
        }
	
}
```

**Generic Error Response**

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