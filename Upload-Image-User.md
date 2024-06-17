### Create Handicrafts

/image/user/(id_user)

This endpoint allows the client to upload their image.

#### Method

- `POST`

#### Authorization

- `Barier Token` :  Used to access the API with JWT. 

#### Request Body
    
- `image` (file, required): The name of the handicraft.  

#### Response

- Status: 200 OK
    
- Content-Type: application/Form-data
    

##### Success Response

``` json
{
    "message": "Success message",
    "data": {
        "image": "image_url",
    }
}

 ```