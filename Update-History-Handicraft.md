### Update History Handicrafts

/history/handicraft/{{history_handicraft_id}}

This endpoint allows the client to create a new history handicraft.

#### Method

- `PUT`

#### Authorization

- `Barier Token` :  Used to access the API with JWT. 

#### Request Body
    
- `done` (boolean): The done of history handicraft.
    
#### Response

- Status: 201 OK
    
- Content-Type: application/json
    

##### Success Response

``` json
{
    "message": "Success message",
    "data": {
        "id": "history_hadicraft_id",
        "handicraft_id": "hadicraft_id",
        "user_id": "user_id",
        "done": "default_false(boolean)",
        "step_number": "detail_handicraft_step(integer)",
        "createAt": "create_time",
        "updateAt": "update_time",
    }
}

 ```