## URL

All API endpoints are based off of `/api/v1`, so if you access Plex Requests via [http://localhost:8000](http://localhost:8000) the API root would be [http://localhost:8000/api/v1](http://localhost:8000/api/v1).

## Authentication

All requests to secured end points requires a valid JSON Web Token (JWT) to authenticate against. A token can be obtained by authenticating against the [login](/lokenx/plex-requests/wiki/Login) end point. They are valid for 14 days from issue. A new token can be obtained from the [refresh-token]() end point if you have a valid token.

Tokens should be included in the Authorization field of the requests Header.

```
Authorization: "ggfehghxjjdh81dogwrzkvh7bdtef6h919e0g4dq"
```

## Content Type

All requests return JSON encoded responses, following the below format:

```
// Valid response structure:
{
    "statusCode": ...,
    "data":       ...,
    "meta":       ...
}

// Error response structure:
{
    "statusCode": ...,
    "error":      ...,
    "message":    ...
}
```
## Endpoints

An `*` indicates the endpoint hasn't been implemented or isn't complete yet.

- [/login](/lokenx/plex-requests/wiki/Login)
- [/refresh-token](/lokenx/plex-requests/wiki/Refresh-Token)
- [/search](/lokenx/plex-requests/wiki/Search)
- [/movies](/lokenx/plex-requests/wiki/Movies)
- [/tv](/lokenx/plex-requests/wiki/TV-Shows) *
- [/issues](/lokenx/plex-requests/wiki/Issues) *
- [/users](/lokenx/plex-requests/wiki/Users) *
- [/settings](/lokenx/plex-requests/wiki/Settings) *
