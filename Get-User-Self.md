### User Self Data

/auth/login

This endpoint allows the client to get user self information.

#### Method

- `GET`

#### Request Authorization
    
- `Barier Token` : Used to access the API with JWT.

#### Response

- Status: 200 OK
    
- Content-Type: application/json
    

##### Success Response

``` json
{
    "message": "Success message",
    "data": {
        "id": "user_id",
        "name": "user_name",
        "email": "user_email",
        "address": "user_address",
        "password": "user_password",
        "image": "user_image",
        "role": "user_role",
        "token": "token_jwt",
        "createdAt": "create_time",
        "updatedAt": "update_time"
    } 
}

 ```