### Recognition Image Waste for identifying Handicrafts

/recognition?page=1

This endpoint allows the client to identify waste they collected and give them Handicraft recomendations that fits

#### Method

- `POST`

#### Authorization

- `Barier Token` :  Used to access the API with JWT. 

#### Request Body
    
- `image` (file, required): image waste to identifying handicraft.

#### Response

- Status: 200 OK
    
- Content-Type: application/json
    

##### Success Response

``` json
{
    "message": "Success message",
    "detected": [
     {
        "id": "waste_id",
        "name": "waste_name",
     }
    ],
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
        ],  
        "tags": [
         "tag_name_1",
         "tag_name_2"
        ],
        "likes": "count_like(integer)",
        "totalStep": "count_step(integer)",
    }
  ],
  "pagination" : {
     "page": "current_page(integer)",
     "pageSize": "total_page(integer)",
     "total_count": "count_handicraft(integer)",
     "last_page": "last_page(integer)",
  }
}

 ```