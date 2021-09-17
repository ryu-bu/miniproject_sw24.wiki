# Fall 2021 Senior Design Mini Project Timeline & Comments

###  Tuesday, September 7
> 5:15 PM - 6 PM @Kilichand Center

* Met up and discussed assignments and tasks. Put up a Trello workspace.
 
* Olivier: The first task was to set up authentication and then get the react-native camera working. 

* Ryuichi: Working on the back end service. Started from researching the firebase REST API, but it did not seem to fit our use case as I was unable to find a way to overwrite it. Decided to use Python Flask and Restful for the REST API development. 

### Friday, September 10
> 3:30 PM - 8:30 PM
* Olivier: Started working on the authentication. First search for authentication with Google Cloud Platform and Credentials. Found out needed bundle identifier that can only be seen with Xcode. Downloads Xcode but finds that compatibility with Expo Go is nonexistent and bundle identifier only works for an IOS application. Expo Go has built-in IOS so, therefore, no bundle identifier. Taking a look into Firebase.

* Ryuichi: Finished up with GET and POST request handlers for the REST API. POST request handler takes the number of servings as a string query, then calls FDA API to get the calories for the product, and finally calculates the total calories by multiplying the retrieved calories by the number of servings. 

> 9:30 PM - 12:00 AM

* Olivier: Tried Okta as another authentication software as compared to firebase. Did not work as too many prerequisites and compatibility issues arise. Followed Expo Go tutorial on authentication with google API. The tutorial was very inadequate on how to further set up the entire login. Trying another workaround with firebase. 

### Saturday, September 11
> 1:45 PM - 4:45 PM

* Olivier: Followed a new workaround for firebase authentication. Ran into many complications such as JavaScript and React version mismatch. Passed authentication process to my partner and I got started on the react-native camera and barcode scanner instead.

> 10:00 PM - 11:30PM

* Ryuichi: Took over the authentication system from Olivier and finished implementing it on the app using Google Cloud and Firebase. Additional components include a Login, Loading, and Main screen. Also, set up a backend database to store user data such as email addresses. 

### Sunday, September 12
> 11:00 AM - 1:00 PM

* Olivier: Working on the react-native barcode scanner. Coded up the necessary components to be integrated during our meeting at 3 PM at the Kilachand Center building. 

> 3:00 PM - 5:00 PM @Kilichand Center

* Olivier: Ran into issues with git and invalid hook calls when compiling the app with new barcode scanner changes. Issues were resolved with the help (a lot of help) of my partner. The app is working with Google login and is capable of scanning barcodes. 

* Ryuichi: Helped troubleshoot and debug issues with barcode scanner code not compiling when running the app. 

> 11:00 PM

* Olivier: Stored barcode in a new variable and console.log the variable. Ryuichi is now able to store this data in the backend. 

### Monday, September 13
> 8:00 PM

* Ryuichi: Created ingredient page. Fixed conflicts in the main branch of Github. Added API call and linked firestore in the main screen. Implemented the API call to our own REST API hosted locally using the barcode retrieved from the scanner. 

### Tuesday, September 14
> 11:00 AM

* Ryuichi: Implement firebase.firestore() to store the barcode, product name, total calories, number of servings, and the date added under the user’s collection to the firebase database. Created a history page to show the user’s intake history. 

> 1:00 PM

* Olivier: Started working on updating the UI to make it a better user experience. Updating project timeline. 

> 5:00 PM - 6:00 PM @Photonics 

* Olivier: Added header and footer with the project name, class information, and creators. 

* Ryuichi: Created Dockerfile to containerize the REST API for the Heroku deployment. The API is now hosted at https://restapi-miniproject.herokuapp.com/calories-record.

### Wednesday, September 15

> 12:30 PM - 1:00 PM

* Olivier: Adding additional UI changes to the login screen, main screen, and history screen. Will finalize and submit pull request tomorrow before final testing and submission. 

> 11:00 PM

* Ryuichi: Adding additional documentation on Github Wiki including file hierarchy, architecture, app design, rest API, etc. 

* Olivier: Moving project timeline and comments to Github Wiki. Add barcode scanner documentation. 

### Thursday, September 16

> 2:00 PM - 5:00 PM

* Almost finished with the project and ready for submission. 

* Olivier: Submitted final pull request for modified UI changes. History screen table now dynamically allocates enough space for product name and description. 

* Ryuichi: Finishing the ingredients page and final write-ups for the documentation. 