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


### Get user JWT token information
| Param | Type | Description         | Value    |
| ----- | :--: | -------------------- | --------- |
| Content-Type | HTTP Header | content type | Content-type: application/json|

    Request
    GET/v1/api/auth/tokenInfo
    
    Response 200 OK (application/json)
    {
        "header": {
            "typ": "JWT",
            "alg": "RS256"
        },
        "payload": {
            "jti": "7b1430a2-dd61-4a47-919c-495cadb1ea7b",
            "iss": "http://enableiot.com",
            "sub": "53fdff4418b547e4241b8358",
            "exp": "2014-10-02T07:53:25.361Z"
        }
    }

***