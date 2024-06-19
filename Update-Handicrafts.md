### Update Handicrafts

/handicrafts/{{handicraft_id}}

This endpoint allows the client to update an existing handicraft.

#### Method

- `PUT`

#### Authorization

- `Barier Token` :  Used to access the API with JWT. 

#### Request Body
    
- `name` (string): The name of the handicraft.
    
- `description` (string): The description of the handicraft.

- `id_user` (string): user id who will make the handicraft.

- `waste` (array): waste used to make handicrafts.

- `tags` (array): tags from handicrafts that have been made.    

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