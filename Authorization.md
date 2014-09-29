This API handles authorization

### Get user JWT token
| Param | Type | Description         | Value    |
| ----- | :--: | -------------------- | --------- |
| Content-Type | HTTP Header | content type | Content-type: application/json|

    Request
    POST /v1/api/auth/token
    {
        "username": "test@example.com",
        "password": "Passw0rd"
    }
    
    Response 200 OK (application/json)
    {
        "token": "eyJ0eXAi..."
    }

* Notes: This call also refreshes the token.
***