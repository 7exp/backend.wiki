### Update User

/users/(user_id)

This endpoint allows the client to update an existing detail handicraft.

#### Method

- `PUT`

#### Authorization

- `Barier Token` :  Used to access the API with JWT. 

#### Request Body
    
- `name` (string): The name of the user.
    
- `email` (string): The email of the user.

- `address` (string): The address of the detail user.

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