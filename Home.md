Welcome to the chffr-api wiki!

All the below enpoints (exception the auth one) should be requested with a authorisation header

| Name           | Content Cell          |
|----------------|-----------------------|
| Authorization  | "JWT " + comma token  |

Available API Endpoints : 

## https://api.comma.ai/v1/me/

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