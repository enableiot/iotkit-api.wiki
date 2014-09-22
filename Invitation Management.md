This API handles Invitations related operations. Invitation to the account can be created by user who is an account administrator. After created, invitation notification will be send as an email message to the specific email account. Invited user has to login into IoT dashboard and the accept/decline received invitation. 

### Get List of Invitation

Get a list of users invited to the specific account.

|Param|Type|Description         |Value    |
|-----|:--:|--------------------|---------|
|Authorization|HTTP Header|Access Token|Authorization: Bearer 23094823424y2i3uy4i2u3y4i2i43uy|
|accountId|URL Slug|The ID of an Account|534da46c820cb9f74a0d3de6|

    Request
    GET /accounts/{accountId}/invites
    
    Response 200 OK
    [
        "test@intel.com",
        "test2@intel.com"
    ]

***

### Create Invitation

Create invitation to the account for specific user (identified by email)

|Param|Type|Description         |Value    |
|-----|:--:|--------------------|---------|
|Authorization|HTTP Header|Access Token|Authorization: Bearer 23094823424y2i3uy4i2u3y4i2i43uy|
|accountId|URL Slug|The ID of an Account|534da46c820cb9f74a0d3de6|

    Request
    POST /accounts/{accountId}/invites
    {
      "email": "test@intel.com",
      "accountId": "0d66c8b6-9f4d-4551-a9c8-d356c2dd033d",
      "accountName": "testAccount"
    }

    Response 201 Created
    {
       "email": "test@intel.com",
       "accountId": "0d66c8b6-9f4d-4551-a9c8-d356c2dd033d",
       "domainId": "0d66c8b6-9f4d-4551-a9c8-d356c2dd033d",
       "_id": "541c4c076600b5129892ce7e",
       "subject": "Enable IoT invitation - Intel(r) Corporation",
       "host": "http://localhost"
    }

***