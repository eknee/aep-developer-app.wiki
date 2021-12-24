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

3. Once logged in click the `Create New Project` button in the top right corner of the browser

   <img src="https://github.com/eknee/adobe-io-developer-app/blob/main/images/wiki/create-new-project.png" width="75%" height="" />

4. Rename your project something descriptive by clicking the `Edit Project` button at the top right of the browser.

   <img src="https://github.com/eknee/adobe-io-developer-app/blob/main/images/wiki/name-project.png" width="75%" height="" />

   Add a name and click `Save`  

   <img src="https://github.com/eknee/adobe-io-developer-app/blob/main/images/wiki/save-project-name.png" width="30%" height="" />

5. Next we need to add an `API` to the project. Click the `Add to Project` button in the top left of the browser  

   <img src="https://github.com/eknee/adobe-io-developer-app/blob/main/images/wiki/add-api-to-project.png" width="75%" height="" />

6. Filter the list of API's by product. Select `Adobe Experience Platform` and then select the `Experience Platform API`. Click `Next` in the lower right of the screen 

   <img src="https://github.com/eknee/adobe-io-developer-app/blob/main/images/wiki/add-experience-platform-apis.png" width="75%" height="" />

7. You know need to provide an ssh key. Adobe gives you two options: `Generate a key pair` or `Upload your public key`. Choose the first option `Generate a key pair` and then click the button `Generate Keypair` in the lower right of the browser  

   <img src="https://github.com/eknee/adobe-io-developer-app/blob/main/images/wiki/generate-key-pair.png" width="75%" height="" />

8. Next you will need to choose a product profile to assign the Adobe I/O project. After selecting a product profile click the button `Save configured API` in the lower right of your browser  
   > Your screen will look different here so select your product profile. If you aren't sure which one to select please reach out to your company's Adobe administrator

   <img src="https://github.com/eknee/adobe-io-developer-app/blob/main/images/wiki/select-product-profile.png" width="75%" height="" />

9. Awesome sauce! You have now setup your 1st Adobe I/O project and you've granted your project access to the Adobe Experience Platform APIs.
   > Note that you can always add more to your project at any time: API, Event, Plugin and Runtime (licensed only). In fact I have another tutorial where we'll do just this which you can find here.

   Now that you have your project setup we want to download the Postman Environment Collection. Near the upper right coroner of your browser window you'll see a button `Download for Postman`. Click it and you should immediately see a file downloaded to your local machine named `service.postman_environment.json`.  Note its location as we'll need it for the next part of this tutorial.  

   <img src="https://github.com/eknee/adobe-io-developer-app/blob/main/images/wiki/download-postman-environment.png" width="75%" height="" />







A successful response should return the payload shown below which is automatically parsed and appended to your environments ACCESS_TOKEN variable.  You can then reference that in all subsequent calls.
```
{
    "token_type": "bearer",
    "access_token": "XXXXXXXX",
    "expires_in": 86399988,
    "psql": "psql 'sslmode=require host=somehostname.platform-query.adobe.io port=80 dbname=prod:all user=someorg@AdobeOrg password=XXXXX'"
}
```