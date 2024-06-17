### Create Detail Handicrafts

/handicrafts/detail/(handicraft_id)

This endpoint allows the client to create a new detail handicraft.

#### Method

- `POST`

#### Authorization

- `Barier Token` :  Used to access the API with JWT. 

#### Request Body
    
- `name` (string, required): The name of the detail handicraft or name of step.
    
- `description` (string, required): The description of the detail handicraft or what should do in this step.

- `step_number` (integer, required): What steps are involved in making handicrafts?

#### Response

- Status: 201 OK
    
- Content-Type: application/json
    

##### Success Response

``` json
{
    "message": "Success message",
    "data": {
        "id": "detail_hadicraft_id",
        "handicraft_id": "hadicraft_id",
        "name": "detail_handicraft_name",
        "description": "detail_handicraft_description",
        "step_number": `detail_handicraft_step(integer)`,
        "createAt": "create_time",
        "updateAt": "update_time",
    }
}

 ```