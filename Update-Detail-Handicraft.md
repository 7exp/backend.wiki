### Update Detail Handicraft

/handicrafts/detail/{{DetailHandicraft_Id}}

This endpoint allows the client to update detail handicraft.

#### Method

- `GET`

#### Request Authorization

- `Barier Token` :  Used to access the API with JWT. 

#### Response

- Status: 200 OK
    
- Content-Type: application/json
    

##### Success Response

``` json
{
    "message": "Success message",
    "data": {
        "id": "detail_handicraft_id",
        "id_handicraft": "handicraft_id",
        "name": "detail_handicraft_name",
        "description": "detail_handicraft_description",
        "image": "detail_handicraft_image",
        "step_number": "detail_handicraft_step(integer)",
        "createdAt": "create_time",
        "updatedAt": "update_time"
    }
}

 ```