# Users
## Get UserInfo
Get user information by specifying user ID.
#### Resource URL
<code>https://api.parallel.com/users/v1/{user_id}</code>
#### Example Request
<code>GET https://api.parallel.com/users/v1/{user_id}</code>
#### Request Header
```
Authorization: Bearer {Bearer_Token}
```
#### Example Response
```json
{
  "user" : {
    "id" : 0000,
    "description" : "",
    "user_image" : "https://storage.googleapis.com/cocalero-pro/user_image/80dd592f.jpg",
    "user_images" : [
      {
        "id" : 4444,
        "url" : "https://storage.googleapis.com/cocalero-pro/user_image/80dd592f.jpg",
        "order" : 1
      }
    ],
    "twitter_id" : "TWITTER_ID",
    "is_twitter" : true,
    "category" : 3,
    "friend_request_id" : null,
    "chat_group_id" : 1111,
    "user_tags" : [
      {
        "deleted_at" : null,
        "id" : 3,
        "updated_at" : "2019-04-10T01:54:11.000+09:00",
        "name" : "社会人",
        "category" : "age",
        "created_at" : "2019-04-10T01:54:11.000+09:00"
      }
    ],
    "user_games" : [
      {
        "uid" : "",
        "id" : 2222,
        "deleted_at" : null,
        "game_id" : 1,
        "created_at" : "2019-08-04T16:30:27.000+09:00",
        "user_id" : 0000,
        "uname" : null,
        "updated_at" : "2019-08-04T16:30:27.000+09:00"
      }
    ],
    "from_messages" : [

    ],
    "name" : "USER_NAME",
    "gender" : "man"
  }
}
```
<br>

## Get Profile
Display my information.

#### Resource URL
<code>https://api.parallel.com/users/v1/{user_id}/status</code>
#### Example Request
<code>GET https://api.parallel.com/users/v1/{user_id}/status</code>
#### Request Header
```
Authorization: Bearer {Bearer_Token}
```
#### Example Response
```json
{
  "user" : {
    "activation" : false,
    "name" : "USER_NAME",
    "friend_request_count" : 0,
    "id" : 0000,
    "token" : "BEARER_TOKEN",
    "twitter_id" : "TWITTER_ID",
    "user_image" : "https://storage.googleapis.com/cocalero-pro/user_image/80dd592f.jpg",
    "dev" : "normal"
  }
}
```