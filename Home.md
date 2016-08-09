Welcome to the chffr-api wiki!

All the below enpoints (exception the auth one) should be requested with a authorisation header

| Name           | Content Cell          |
|----------------|-----------------------|
| Authorization  | "JWT " + comma token  |

Available API Endpoints : 


- [/v1/auth/](#httpsapicommaaiv1auth)
- [/v1/me/](#httpsapicommaaiv1me)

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

