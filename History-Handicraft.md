### Create History Handicrafts

/history/handicraft

This endpoint allows the client to create a new history handicraft.

#### Method

- `POST`

#### Authorization

- `Barier Token` :  Used to access the API with JWT. 

#### Request Body
    
- `id_handicraft` (string, required): The handicraft ID used to track the addition history of the handicraft.
    
- `id_user` (string, required): The user id of the created handicraft or.

- `step_number` (integer, required): What steps are involved in making handicrafts?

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