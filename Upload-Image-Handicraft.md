### Upload Image Handicraft

/image/detailhandicraft/(handicraft_id)

This endpoint allows the client to upload their handicraft image .

#### Method

- `PUT`

#### Authorization

- `Barier Token` :  Used to access the API with JWT. 

#### Request Body `(Form-data)`
    
- `image` (file, required): The image from user machine for image handicraft.  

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