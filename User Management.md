This API handles Users

### Create a User

    Request
    POST /users
    {
        "email": "user1@example.com",
        "password": "Passw0rd"
    }
    
    Response 201 CREATED (application/json)
    { 
        email: "user1@example.com"
        id: "53e95985c8406a147700b94d"
    }

#### Results
|HTTP Response|Message|Meaning|
|-------------|-------|-------|
| 409 | {"code":2409,"message":"User already exists"} | The email address has already been used |
| 400 | {"code":2401,"message":"Password too Weak"} | The password does not meet the entropy requirements |

#### Notes:
1. This request does not require an authentication token. The call will be rate-limited.
 
***

### Get User information
| Param | Type | Description         | Value    |
| ----- | :--: | -------------------- | --------- |
| Authorization | HTTP Header | Access Token | Authorization: Bearer 23094823424y2i3uy4i2u3y4i2i43uy |
| userId | URL Slug | The ID of a user. This was returned when the user was created. If you don't have the userId but have user credentials, you can obtain an [Authorization Token](Authorization-API#rest-api-for-get-a-new-authorization-token-users) and then get the [Authorization Token Info](Authorization-API#rest-api-for-getting-authorization-token-info). The UserId will be the subject of the token payload. If the result body were converted to a JavaScript object, the userId would be at result["payload"]["sub"] | 53e95985c8406a147700b94d |

    Request
    GET /users/{userId}
    
    Response 200 OK (application/json)
    {
        "id":"53e95985c8406a147700b94d",
        "accounts":{
            "e5d969cd-e7fa-404e-a1e5-f4ce138f62c3":{
                "name":"Group1_Account",
                "role":"admin",
                "healthTimePeriod":86400
            }
        },
        "attributes":{
            "phone":"123456789",
            "another_attribute":"another_value"
        },
        "email":"user1@example.com",
        "termsAndConditions":true,
        "verified":true
    }
***

### Update a User
| Param | Type | Description         | Value    |
| ----- | :--: | -------------------- | --------- |
| Authorization | HTTP Header | Access Token | Authorization: Bearer 23094823424y2i3uy4i2u3y4i2i43uy |
| userId | URL Slug | The ID of an User | 53e95985c8406a147700b94d |

    Request
    PUT /users/{userId}
    {
        "id":"53e94877c8406a147700b8d6", 
        "accounts": {
            "b74729f9-d608-4a23-bef1-93ef57019344":"admin",
            "f648e7be-06eb-4d21-920c-3e451d585af9":"admin"                
        }, 
        "attributes":{
            "phone":"123456789",
            "another_attribute":"another_value",
            "new":"next_string_value"
        },
        "email":"user1@example.com", 
        "verified":true,
        "termsAndConditions":true
    }
    Response 200
***

### Delete a User

Delete a User.

| Param | Type | Description         | Value    |
| ----- | :--: | -------------------- | --------- |
| Authorization | HTTP Header | Access Token | Authorization: Bearer 23094823424y2i3uy4i2u3y4i2i43uy |
| userId | URL Slug | The ID of a User | 53e95985c8406a147700b94d |
    
    Request
    DELETE /users/{userId}

    Response 204