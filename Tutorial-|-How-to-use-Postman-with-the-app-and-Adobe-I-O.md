# Overview

In this tutorial you'll learn how to leverage the [Adobe I/O Developer App]() to generate an access token to use with the Adobe application APIs.

## Pre-requisites
* Adobe I/O Developer App
* Postman
* Adobe I/O Project
 
***

# Step-by-Step Guide

## Import the Adobe I/O Auth Postman Collection
1. Download and install the Adobe I/O Developer App -> instructions can be found [here](wiki/Tutorial-%7C-How-to-download-and-install-the-app)
1. Download and install [Postman](https://www.postman.com/downloads/)
1. Open Postman and click on `File -> Import` from the application menu  

   <img src="https://github.com/eknee/adobe-io-developer-app/blob/main/images/wiki/postman-menu-import.png" width="25%" height="" />

1. Drag 'n drop or open the directory and select the `Adobe I-O Auth.postman_collection.json` file from repo you downloaded in `step 1`  

   <img src="https://github.com/eknee/adobe-io-developer-app/blob/main/images/wiki/postman-select-file.png" width="50%" height="" />

1. Click `Import`  

   <img src="https://github.com/eknee/adobe-io-developer-app/blob/main/images/wiki/postman-import-file.png" width="50%" height="" />

1. Navigate to your default workspace in postman and you should now see a collection named `Adobe I/O Auth`  

   <img src="https://github.com/eknee/adobe-io-developer-app/blob/main/images/wiki/postman-adobe-io-auth-collection.png" width="30%" height="" />



## Setup your Adobe I/O Project
1. Open a browser window and navigate to the below url:
   ```
   https://console.adobe.io
   ```
   <img src="https://github.com/eknee/adobe-io-developer-app/blob/main/images/wiki/adobe-io-login.png" width="50%" height="" />  

2. Create an Adobe ID or login with your existing Adobe ID `<email>/<password>`

   > Note in order to use Experience Cloud product API's and subscribe to events your company administrator must assign you the necessary permissions and developer rights per Adobe application via the Adobe Admin Console. You can learn more at this link.
   >    
   > _*The remaining part of this tutorial assumes you have access to Experience Platform and have been assigned the appropriate permissions and developer rights_

3. Once logged in create a new project  

   <img src="https://github.com/eknee/adobe-io-developer-app/blob/main/images/wiki/create-new-project.png" width="75%" height="" />

4. Rename your project something descriptive by clicking the `Edit Project` button at the top right of the screen  

   <img src="https://github.com/eknee/adobe-io-developer-app/blob/main/images/wiki/name-project.png" width="75%" height="" />
   <img src="https://github.com/eknee/adobe-io-developer-app/blob/main/images/wiki/save-project-name.png" width="30%" height="" />



A successful response should return the payload shown below which is automatically parsed and appended to your environments ACCESS_TOKEN variable.  You can then reference that in all subsequent calls.
```
{
    "token_type": "bearer",
    "access_token": "XXXXXXXX",
    "expires_in": 86399988,
    "psql": "psql 'sslmode=require host=somehostname.platform-query.adobe.io port=80 dbname=prod:all user=someorg@AdobeOrg password=XXXXX'"
}
```