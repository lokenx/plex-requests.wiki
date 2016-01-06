## POST

**Summary**

Authenticate with valid Plex credentials or the admin user to get a valid JWT to use with all other endpoints.

**Parameters**

HTTP Header Authorization in the standard format:

```
Authorization: Basic QWxhZGRpbjpvcGVuIHNlc2FtZQ==
```

**Returned JSON**

```
{
    "statusCode": 200
    "data": {
        "token": ggfehghxjjdh81dogwrzkvh7bdtef6h919e0g4dq
    },
    "meta":       ...
}
```