### Upload User Image Profile

/image/user/{{user_id}}

This endpoint allows the client to upload their profile image.

#### Method

- `PUT`

#### Authorization

- `Barier Token` :  Used to access the API with JWT. 

#### Request Body `(Form-data)`
    
- `image` (file, required): The image from user machine for profile image.  

#### Response

- Status: 200 OK
    
- Content-Type: application/json
    

##### Success Response

``` json
{
    "message": "Success message",
    "data": {
        "image": "image_url",
    }
}

 ```