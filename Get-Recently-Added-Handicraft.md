### Get Recently Added Handicraft 

/dashboard/recently?page=1

This endpoint allows the client to get recently handicraft just added for user with pagination.

#### Method

- `GET`

#### Request Authorization

- `Barier Token` :  Used to access the API with JWT. 

#### Request Params
    
- `page` (string): page for pagination recently added.   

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
  "pagination" : {
     "page": "current_page(integer)",
     "pageSize": "total_page(integer)",
     "total_count": "count_handicraft(integer)",
     "last_page": "last_page(integer)",
  }
}

 ```