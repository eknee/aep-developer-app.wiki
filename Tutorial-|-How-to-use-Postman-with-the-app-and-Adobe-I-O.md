# Overview

In this tutorial you'll learn how to leverage the [Adobe I/O Developer App]() to generate an access token to use with the Adobe application APIs.

## Pre-requisites
* Adobe I/O Developer App
* Postman
* Adobe I/O Project
 
***

# Step-by-Step Guide

1. Download and install the Adobe I/O Developer App -> instructions can be found [here](wiki/Tutorial-%7C-How-to-download-and-install-the-app)
1. Download and install [Postman](https://www.postman.com/downloads/)
1. Open Postman and click on `File -> Import`
   
1. Import the postman collection from repo you downloaded in `step 1` named `Adobe I-O Auth.postman_collection.json`
1. 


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