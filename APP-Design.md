This app was developed using React Native, Expo, and Google Firebase.

### Pages
* Login Screen: Users will first see this page for signing in using their Google Account.
* Main Screen: This page contains a barcode scanner and a text input for servings, so users can calculate the total calorie intake. 
* History Screen: This page displays the history of the user's calorie intakes. 

### Authentication
Firebase and Google cloud were used to enable the authentication via Google accounts. The user information will then be stored in the Firebase's realtime database. 

### Barcode Scanner

### API Call
The app calls the REST API hosted at https://restapi-miniproject.herokuapp.com/calories-record, with the serving number in a query parameter and the barcode in its POST call. Following is an API POST request format:

**URL**: `https://restapi-miniproject.herokuapp.com/calories-record?type=barcode&servings={serving_number}` <br>
**POST Request Body**:
```
{
    "name": "string",
    "email": "string",
    "barcode": "string"
}
```


The details on this API are discussed in the [REST API wiki page](https://github.com/ryu-bu/miniproject_sw24/wiki/REST-API). 



