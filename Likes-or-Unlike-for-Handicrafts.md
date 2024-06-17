### Like or Unlike for Handicraft

/likes

This endpoint allows the client to like a handicraft.

#### Method

- `POST`

#### Authorization

- `Barier Token` :  Used to access the API with JWT. 

#### Request Body
   
- `id_user` (string, required): user id who will like the handicraft.

- `id_user` (string, required): Handicraft ID that will be liked.

#### Response

- Status: 200 OK
    
- Content-Type: application/json
    

##### Success Response

``` json
{
    "message": "Success message",
    "data": {
        "id": "like_id",
        "id_user": "user_id",
        "id_handicraft": "handicraft_id",
    }
}

 ```