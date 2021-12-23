# Overview


***

# Step-by-Step Guide

1. Import the postman collection from the directory you downloaded the repo into [Adobe I/O Auth Collection](postman/Adobe%20I-O%20Auth.postman_collection.json).  You should see the following in postman  
![Screenshot](images/postman_collection.png)

The request is pre-configured to use use the existing postman environment variables you can download with your integration in Adobe I/O  

![Screenshot](/images/postman_request.png)

A successful response should return the payload shown below which is automatically parsed and appended to your environments ACCESS_TOKEN variable.  You can then reference that in all subsequent calls.
```
{
    "token_type": "bearer",
    "access_token": "XXXXXXXX",
    "expires_in": 86399988,
    "psql": "psql 'sslmode=require host=somehostname.platform-query.adobe.io port=80 dbname=prod:all user=someorg@AdobeOrg password=XXXXX'"
}
```