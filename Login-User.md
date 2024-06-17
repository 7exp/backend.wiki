### Login User

/auth/login

This endpoint allows the client to log in a user.

#### Method

- `POST`

#### Request Body
    
- `email` (string, required): The email address of the user.
    
- `password` (string, required): The password for the user account.
    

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
        "email": "user_email"
    }
    "token": "jwt_token" 
}

 ```