## Collections
* users
* productType
* packaging
* products
* dailyStocks
* shopProfile

### users
* id
* username
* password
* shopCodes - []
* createdat
* updatedat

### productType
* id
* name

### packaging
* id
* unit

### products
* id
* code (temp)
* name
* packaging (embed)
* prodctType (embed)
* shopCode
* createdat
* updatedat

### dailyStocks
* id
* product
* qtyIn
* qtyOut
* date
* totalQty
* createdate
* updatedate

### shopProfile
* id
* code
* name
* location
* createdate
* updatedate