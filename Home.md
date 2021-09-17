# Welcome to the miniproject_sw24 wiki!

This is a EC643 Senior Design mini project developed by Ryuichi Ohhata and Olivier Chen. <br>
Our goals are to:
1. Use Google account to authenticate users
2. Scan a barcode of a food product to get calories
3. Show the history of  user's intakes 

**Only works on IOS devices**

Please contact Ryuichi Ohhata at ryu74@bu.edu for credentials for testing. 

## This wiki also has the following documentations:
* [App Design](https://github.com/ryu-bu/miniproject_sw24/wiki/App-Design)
* [REST API](https://github.com/ryu-bu/miniproject_sw24/wiki/REST-API)
* [Timeline & Comments](https://github.com/ryu-bu/miniproject_sw24/wiki/Timeline-&-Comments)

## Local Deployment
Please refer to the README files in app and restapi directories for their local deployments instructions. 

## File Hierarchy
The root directly consists of two directories: app for the mobile application, and restapi for the REST API service.<br>
Please refer to the following tree for the file hierarchy. 
```
.
├── README.MD
├── app
│   ├── App.js
│   ├── README.md
│   ├── app.json
│   ├── assets
│   │   ├── adaptive-icon.png
│   │   ├── favicon.png
│   │   ├── icon.png
│   │   └── splash.png
│   ├── babel.config.js
│   ├── config.js
│   ├── package.json
│   ├── screens
│   │   ├── HistoryScreen.js
│   │   ├── Ingredients.js
│   │   ├── LoadingScreen.js
│   │   ├── LoginScreen.js
│   │   └── MainScreen.js
│   └── yarn.lock
├── img
│   └── mini_project.png
├── restapi
│   ├── Dockerfile
│   ├── README.md
│   ├── app.py
│   ├── models
│   │   └── ingredient_model.py
│   ├── requirements.txt
│   └── resources
│       └── Ingredients.py
└── yarn.lock

7 directories, 25 files
```

## Architecture 
![architecture image](https://github.com/ryu-bu/miniproject_sw24/blob/main/img/mini_project.png)

## Demo
https://drive.google.com/file/d/1hIsCCWGG2JZvpBYVOTItFOG3IsK6jRVI/view?usp=sharing
