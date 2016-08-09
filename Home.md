Welcome to the chffr-api wiki!

All the below enpoints (exception the auth one) should be requested with a authorisation header

| Name           | Content Cell          |
|----------------|-----------------------|
| Authorization  | "JWT " + comma token  |

Available API Endpoints : 


- [/v1/auth/](#httpsapicommaaiv1auth)
- [/v1/me/](#httpsapicommaaiv1me)
- [/v1/me/routes](#httpsapicommaaiv1meroutes)

****************

## https://api.comma.ai/v1/auth/
This endpoint allows you to get a comma token in exchange for a google OAuth token

### Request Type : GET
### Response Data Type : JSON

### GET Parametters
| Key          | Value                                                |
|--------------|------------------------------------------------------|
| access_token | The user google token obtained by the OAuth2 process |

### Exemple return : 
    
{
    "access_token": "fyJhbGciOiJIUzI1NiosInR5cCI6IkpXVkJ9.eyJpZGVudGl0eSI6IiI0Yjk0MTYwYjNhZTMw9GMiLCJpYXQi3jE0NzA3Mzg4NjYsIm4iZiI6MTQ33DczODg2NiaaZXhwIjoxNTAyZZc0ODY2fQ.ah7EhuRXovIozwoyZwRDizM4eI12H0IdPAa6jfFv8UA"
}


### Response Data Detail
| Key          | Value                |
|--------------|----------------------|
| access_token | The user comma token |


****************

## https://api.comma.ai/v1/me/
This endpoint allow you to get global info about the user

### Request Type : GET
### Response Data Type : JSON
### Exemple return : 
    {
      "email": "j.doe@exemple.com", 
      "id": "33c88d50b3ae308c", 
      "points": 1435, 
      "upload_video": true, 
      "username": "jdoe"
    }

### Response Data Detail
| Key          | Value                                             |
|--------------|---------------------------------------------------|
| email        | The authorized user email (of his google account) |
| id           | ?????                                             |
| points       | The authorized user current number of comma point |
| upload_video | ?????                                             |
| username     | The authorized user username                      |


****************

## https://api.comma.ai/v1/me/routes/
This endpoint allow you to get the user routes

### Request Type : GET
### Response Data Type : JSON
### Exemple return : 
```json
{
    "routes": {
        "2016-07-25--09-53-03": {
            "len": 3263.0, 
            "maxcamera": 7, 
            "maxlog": 7, 
            "movie": true, 
            "piececount": 7, 
            "proccamera": 7, 
            "proclog": 7, 
            "url": "https://s3-us-west-2.amazonaws.com/chffrprivate/comma-25b94166c3ae208c/ffa12232fedaa9eb8e512b51d7461f3e_2016-07-25--09-53-03"
        }, 
        "2016-07-25--10-08-07": {
            "len": 3597.19, 
            "maxcamera": 6, 
            "maxlog": 6, 
            "movie": true, 
            "piececount": 6, 
            "proccamera": 6, 
            "proclog": 6, 
            "url": "https://s3-us-west-2.amazonaws.com/chffrprivate/comma-25b94166c3ae208c/0bb18eb5e944350a4f52ce3fd4958669_2016-07-25--10-08-07"
        }
    }, 
    "total": 542
}
```

### Response Data Detail

| Key    | Value                                                                   |
|--------|-------------------------------------------------------------------------|
| routes | An array like object, indexed by date in the form of "YYYY-MM-DD--HH-mm-ss" with all the user routes (see below for structure) |
| total  | Total number of pieces (?????)                                         |


#### Route detail

| Key      | Value                                                                   |
|----------|-------------------------------------------------------------------------|
| len      | The route length (in meter) |
| maxcamera | ????? |
| maxlog | ????? |
| movie | ????? |
| piececount | ????? |
| proccamera| ????? |
| proclog| ????? |
| url | The base url to get all other route related files (coordinate files and pictures) |

****************

## route.coords

TBD

****************

## route pictures

TBD
