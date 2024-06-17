### Get Continue History

/dashboard/continue?query=related to handicrafts

This endpoint allows the client to get handicraft by searching related to handicrafts.

#### Method

- `GET`

#### Request Authorization

- `Barier Token` :  Used to access the API with JWT. 

#### Request Params
    
- `query` (string): query for searching handicraft.   

#### Response

- Status: 200 OK
    
- Content-Type: application/json
    
##### Success Response

``` json
{
    "message": "Success message",
    "data": [
    {
        "id": "hadicraft_id",
        "name": "handicraft_name",
        "description": "handicraft_description",
        "image": "image_handicraft_url"
        "id_user": "user_id",
        "createdAt": "create_time",
        "updatedAt": "update_time",
        "createedBy": "user_name",
        "image_user": "user_image",
        "waste": [
         "waste_name_1",
         "waste_name_2"
        ],  
        "tags": [
         "tag_name_1",
         "tag_name_2"
        ],
        "likes": "count_like(integer)",
        "totalStep": "count_step(integer)",
    }
  ],
}

 ```