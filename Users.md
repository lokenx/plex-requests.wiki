### GET: `/users`

**Summary**

Returns an array of users. Limited to 10 items per call. Can request more content by passing the `page` URL query.

**Parameters**

Pagination is supported via URL query parameters.

```
http://localhost:8000/api/v1/users?page=2
```

**Returned JSON**

```
{
    statusCode: 200,
    data: [
        {
            "username": "plexuser",
            "email": "user@plex.com",
            "created": "2016-01-07T01:06:03.860Z",
            "_id": "V9hCBdxw0fTECjvx"
        }
    ]
    meta: {}
}
```

***

### GET: `/users/{username}`

**Summary**

Returns an individual user object.

**Parameters**

The `username` query should be an user's username

```
http://localhost:8000/api/v1/users/plexuser
```

**Returned JSON**

```
{
    statusCode: 200,
    data: {
        "username": "plexuser",
        "email": "user@plex.com",
        "created": "2016-01-07T01:06:03.860Z",
        "_id": "V9hCBdxw0fTECjvx"
    },
    meta: {}
}
```

***

### DELETE: `/users`

**Summary**

Removes a user from Plex Requests. This requires authenticating with an admin user JWT.

**Parameters**

The user's username should be provided in the body, JSON encoded.

```
{
    "username": "plexuser"
}
```

**Returned JSON**

```
{
    "statusCode": 200,
    "data": {
        "message": "Removed the user plexuser"
    },
    "meta": {}
}  
```

***

### PUT: `/users`

**Summary**

Updates a single user object. All fields can be updated so requires the full object. This requires authenticating with an admin user JWT.

**Parameters**

user object should be provided in the body, JSON encoded.

```
{
    "username": "plexuser",
    "email": "user@plex.com",
    "created": "2016-01-07T01:06:03.860Z",
    "_id": "V9hCBdxw0fTECjvx"
}
```

**Returned JSON**

```
{
    "statusCode": 200,
    "data": {
        "username": "plexuser",
        "email": "user@plex.com",
        "created": "2016-01-07T01:06:03.860Z",
        "_id": "V9hCBdxw0fTECjvx"
    },
    "meta": {}
}
```
