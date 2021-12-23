# Overview  
Below is a detailed set of instructions for how you can deploy and use the application:

* Deploy and Install the adobe-io-developer-app
* How to use the app with Postman
* How to use the app with Adobe I/O Webhooks




***


## Deploy and Install the adobe-io-developer-app:
_This instruction list applies for users installing via linux or WSL_

1. Download the [adobe-io-developer-app](https://github.com/eknee/adobe-io-developer-app.git) repo to your local computer  

   ```
   git clone https://github.com/eknee/adobe-io-developer-app.git <your-directory>
   ``` 

1. In order to run the app you must have node.js installed. If you don't please follow the directions below. If you do skip to step 3

   1. Download and install [node.js](https://nodejs.org/en/download/)
      ```
      sudo apt-get install nodejs
      ```

   1. Download and install npm (node package manager)  
      ```
      sudo apt-get install npm
      ```

1. In the directory you cloned the git repo in run the following command to install the dependencies

      ```
      npm install
      ```

1. The app should now be installed on your local machine. You can run it by simply executing the following command:

   ```
   node /<directory>/app.js
   ```

   You should then see the following response in your console:
   `Started server at http://localhost:3000`

***

## How to use the app with Postman

### Setup Postman
Import the postman collection from the directory you downloaded the repo into [Adobe I/O Auth Collection](postman/Adobe%20I-O%20Auth.postman_collection.json).  You should see the following in postman  
![Screenshot](images/postman_collection.png)

The request is pre-configured to use use the existing postman environment variables you can download with your integration in Adobe I/O  
![Screenshot](images/postman_request.png)

A successful response should return the payload shown below which is automatically parsed and appended to your environments ACCESS_TOKEN variable.  You can then reference that in all subsequent calls.
```
{
    "token_type": "bearer",
    "access_token": "XXXXXXXX",
    "expires_in": 86399988,
    "psql": "psql 'sslmode=require host=somehostname.platform-query.adobe.io port=80 dbname=prod:all user=someorg@AdobeOrg password=XXXXX'"
}
```