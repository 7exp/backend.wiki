### Register User

/auth/register

This endpoint allows the client to register a new user.

#### Method

- `POST`

#### Request Body

- `name` (string, required): The name of the user.
    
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
}

 ```