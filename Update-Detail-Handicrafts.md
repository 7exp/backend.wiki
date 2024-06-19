### Update Handicrafts

/handicrafts/detail/{{detail_handicraft_id}}

This endpoint allows the client to update an existing detail handicraft.

#### Method

- `PUT`

#### Authorization

- `Barier Token` :  Used to access the API with JWT. 

#### Request Body
    
- `name` (string): The name of the detail handicraft.
    
- `description` (string): The description of the detail handicraft.

#### Response

- Status: 200 OK
    
- Content-Type: application/json
    

##### Success Response

``` json
{
    "message": "Success message",
    "data": {
        "id": "detail_hadicraft_id",
        "id_handicraft": "hadicraft_id",
        "name": "detail_handicraft_name",
        "description": "detail_handicraft_description"
        "step_number": "detail_handicraft_step(integer)",
        "createdAt": "create_time",
        "updateAt": "update_time"
    }
}

 ```