REST API was developed using Python3 Flask and Restful. URL: https://restapi-miniproject.herokuapp.com/calories-record

## Environmental Variable
In order to have this running, .env file needs to be put under the restapi directory, with the following variable:
```
API_KEY=your_fda_api_key
```

## POST Request Handler
There are two query strings: type and servings. 
type: barcode or ingredients. When type=barcode, the handler expects to receive a barcode in the POST request body. When type=ingredients, the handler expects to receive a list of ingredients in string in the body.

Example for making barcode and 2 servings POST request: `https://restapi-miniproject.herokuapp.com/calories-record?type=barcode&servings=2` <br>
Format for type=barcode POST Request body:
```
{
    "name": "string",
    "email": "string",
    "barcode": "string"
}
```
Format for type=ingredients POST Request body:
```
{
    "name": "string",
    "email": "string",
    "ingredients": []
}
```
Then the handler saves the following data in the API's in-memory variable.
```
[
  {
    "email": "string", 
    "ingredients": [], 
    "name": "string", 
    "product_name": "string", 
    "servings": int, 
    "total_calories": int, 
    "type": "string"
  }
]
```

## GET Request Handler
Returns with the records stored in-memory. This is for the debugging purpose only, therefore there is no practical use as the in-memory data will be lost when the server shuts off. (Heroku server shuts off after a certain idle time)

## Deployment
Deployment via Docker container and Heroku.


