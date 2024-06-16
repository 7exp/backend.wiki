### Delete Handicrafts

/handicrafts/(handicraft_id)

This endpoint allows the client to delete an existing handicraft.

#### Method

- `DELETE`

#### Authorization

- `Barier Token` :  Used to access the API with JWT. 


#### Response

- Status: 200 OK
    
- Content-Type: application/json
    

##### Success Response

``` json
{
    "message": "Success message",
    "data": {
        "id": "hadicraft_id",
        "name": "handicraft_name",
        "description": "handicraft_description"
        "id_user": "user_id",
        "waste": [
         "waste_name_1",
         "waste_name_2"
        ],  
        "tags": [
         "tag_name_1",
         "tag_name_2"
        ],
    }
}

 ```