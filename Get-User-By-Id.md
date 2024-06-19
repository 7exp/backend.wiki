### User Data by Id

/users/{{user_id}}

This endpoint allows the client to get user by id information.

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
        "image": "user_image"
    }
}

 ```