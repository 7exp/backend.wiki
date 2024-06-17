### Create Handicrafts

/handicrafts

This endpoint allows the client to create a new handicraft.

#### Method

- `POST`

#### Authorization

- `Barier Token` :  Used to access the API with JWT. 

#### Request Body
    
- `name` (string, required): The name of the handicraft.
    
- `description` (string, required): The description of the handicraft.

- `id_user` (string, required): user id who will make the handicraft.

- `waste` (array, required): waste used to make handicrafts.

- `waste` (array, required): tags from handicrafts that have been made.    

#### Response

- Status: 201 OK
    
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