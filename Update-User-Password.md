### Update User Password

/users/{{user_id}}

This endpoint allows the client to update an existing user password.

#### Method

- `PUT`

#### Authorization

- `Barier Token` :  Used to access the API with JWT. 

#### Request Body
    
- `oldPassword` (string, required): The old password of the user have logged in.
    
- `newPasswrod` (string, required): The new password of the user have logged in.

#### Response

- Status: 200 OK
    
- Content-Type: application/json
    
##### Success Response

``` json
{
    "message": "Success message",
    "data": []
}

 ```