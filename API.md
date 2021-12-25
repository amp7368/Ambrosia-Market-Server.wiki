### The port may be moved to 8080 later.
### http may turn to https later

# Base URL: http://appleptr16.com:8082/ambrosia

***

### ItemMetaUpload upload a transaction
#### POST
#### URL = `/transaction/submit/meta`
#### Parameters
##### password = {the password given to you}
#### Body
##### Json from the example at [todo insert link here]

***

### ItemImageUpload upload a transaction
#### POST
#### URL = `/transaction/submit/image`
#### Parameters
##### password = {the password given to you}
##### id = {the id returned by ItemMetaUpload}
#### Body
##### a png of the image
