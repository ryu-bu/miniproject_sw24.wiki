This app was developed using React Native, Expo, and Google Firebase.

## Pages
* Login Screen: Users will first see this page for signing in using their Google Account.
* Main Screen: This page contains a barcode scanner and a text input for servings, so users can calculate the total calorie intake. 
* History Screen: This page displays the history of the user's calorie intakes in a table. Current user's name and the total calories will be displayed above the table. 
* Ingredients Screen: This page takes ingredients as inputs, then call the REST API to get the total calories of those ingredients. 

## Authentication
Firebase and Google cloud was used to enable the authentication via Google accounts. The user information will then be stored in the Firebase's real-time database. 

## Barcode Scanner
React-native Expo barcode scanner uses the device's front camera to scan barcodes and record the barcode type and number. The scanner first calls upon the Permission API for access to the device's camera. After scanning, functions are called to store the data, stop scanning, and a button gives the user an option to scan again. 

## API Call
The app calls the REST API hosted at https://restapi-miniproject.herokuapp.com/calories-record, with the serving number in a query parameter and the barcode in its POST call once the user scans a barcode, input the serving number, then hit the Get Calories button. Following is an API POST request format:

**URL**: `https://restapi-miniproject.herokuapp.com/calories-record?type=barcode&servings={serving_number}` <br>
**POST Request Body for Barcode**:
```
{
    "name": "string",
    "email": "string",
    "barcode": "string"
}
```
**POST Request Body for Ingredients**:
```
{
    "name": "string",
    "email": "string",
    "ingredients": []
}
```
**Return message**
```
{
    "message": "string",
    "calories": int,
    "product_name": "string"
}
```
The details on this API are discussed in the [REST API wiki page](https://github.com/ryu-bu/miniproject_sw24/wiki/REST-API). The barcode, product's name, number of servings, calories, and the date and time recorded will be stored in the Firestore, which is discussed in the following section.

## Firebase Firestore
As mentioned in the Authentication section, Firebase authentication and a real-time database are used for the user login. Firestore, a different database that is specialized in querying and handling large data, is also used to record the user's intakes. Following is the Firestore's structure.

/Users/{uid}/calories-record/{time_recorded} . All the users are stored under the Users collection as documents, and the calories-record collection has the user's intake documents with the record time as their keys. 

## Environmental variables 
In order to make the app work, config.js needs to be put under the app directory, with the following variables with the Firebase credentials and OAuth2 Client ID:
```
export const firebaseConfig = {

    apiKey: "user_defined",

    authDomain: "user_defined",
  
    databaseURL: "user_defined",
  
    projectId: "user_defined",
  
    storageBucket: "user_defined",
  
    messagingSenderId: "user_defined",
  
    appId: "user_defined",
  
    measurementId: "user_defined"
  

};

export const iosClientConfig = {
    IOS_CLIENT_ID: "user_defined"
}


export const restApiConfig = {
    ENDPOINT: "https://restapi-miniproject.herokuapp.com"
}

```