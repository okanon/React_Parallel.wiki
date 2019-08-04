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
<br>

## Request Friend
Make a friend request to the user by specifying the `user_id`.
#### Resource URL
<code>https://api.parallelgame.com/v1/users/{id}/friend_requests</code>

#### Example Request
<code>POST https://api.parallelgame.com/v1/users/{id}/friend_requests</code>

#### Request Header
```
Authorization: Bearer {Bearer_Token}
```

#### Request Body
```json
{
  "friend_request" : {
    "to_id" : "{user_id}"
  }
}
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

## Show Maybe Friends
Show Twitter friends who are using parallel apps.

#### Resource URL
<code>https://api.parallelgame.com/v1/users/{user_id}/user_friends/maybe_friends</code>

#### Example Request
<code>GET https://api.parallelgame.com/v1/users/{user_id}/user_friends/maybe_friends</code>

#### Request Header
```
Authorization: Bearer {Bearer_Token}
```

#### Example Response
```json
{
  "friends" : [
    {
      "gender" : "man",
      "id" : 1111,
      "user_image" : "https://storage.googleapis.com/cocalero-pro/user_image/d0cce413.jpg",
      "twitter_id" : "TWITTER_ID",
      "name" : "USER1"
    },
    {
      "gender" : "woman",
      "id" : 2222,
      "user_image" : "https://storage.googleapis.com/cocalero-pro/user_image/d0cce414.jpg",
      "twitter_id" : "TWITTER_ID",
      "name" : "USER2"
    }
  ]
}
```
<br>

# Search
## Find Users
Set keywords and search for users.

#### Resource URL
<code>https://api.parallelgame.com/v1/users/{id}/user_friends/search</code>

#### Example Request
<code>GET https://api.parallelgame.com/v1/users/{id}/user_friends/search?query=test</code>

#### Request Header
```
Authorization: Bearer {Bearer_Token}
```

#### Paramaters
```
query=test
```

#### Example Response
```json
{
  "friends" : [
    {
      "gender" : "man",
      "category" : 3,
      "friend_request_id" : null,
      "id" : 0000,
      "user_image" : "https://storage.googleapis.com/cocalero-pro/user_image/31a62d1d.jpg",
      "name" : "USER1",
      "twitter_id" : "TWITTER_ID"
    },
    {
      "gender" : "woman",
      "category" : 3,
      "friend_request_id" : null,
      "id" : 1111,
      "user_image" : "https://storage.googleapis.com/cocalero-pro/user_image/fde35fc2.png",
      "name" : "USER2",
      "twitter_id" : "TWITTER_ID"
    }
  ]
}
```