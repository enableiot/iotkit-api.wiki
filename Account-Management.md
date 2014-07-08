This API handles Accounts and User related operations

There will be an API token representing each account. It will have a role of "super user". 
An admin can change the token at any time using the UI.

### Create an Account
|Param|Type|Description         |Value    |
|-----|:--:|--------------------|---------|
|Authorization|HTTP Header|Access Token|Authorization: Bearer 23094823424y2i3uy4i2u3y4i2i43uy|

    Request
    POST /accounts
    {
        "name": "New Name"
    }
    
    Response 201 CREATED (application/json)
    { 
        "id": "534da46c820cb9f74a0d3de6",
        "name": "demo5",
        "api_key": "lirish287o2",
        "on": 1397597292446
    }
***

### Get Account information
|Param|Type|Description         |Value    |
|-----|:--:|--------------------|---------|
|Authorization|HTTP Header|Access Token|Authorization: Bearer 23094823424y2i3uy4i2u3y4i2i43uy|
|accountId|URL Slug|The ID of an Account. In order to obtain the Account Id, we need first obtain an [Authorization Token](https://github.com/enableiot/iotkit-api/wiki/Authorization-API#rest-api-for-get-a-new-authorization-token-users) and then get the [Authorization Token Info](https://github.com/enableiot/iotkit-api/wiki/Authorization-API#rest-api-for-getting-authorization-token-info) |534da46c820cb9f74a0d3de6|

    Request
    GET /accounts/{accountId}
    
    Response 200 OK (application/json)
    {
        "name": "sampleaccount",
        "api_key": "ZXTuelZUTf",
        "public_id": "321ef007-8449-477f-9ea0-d702d77e64b9",
        "healthTimePeriod": 86400,
        "created": 1404415261310,
        "updated": 1404415261310,
        "exec_interval": 120,
        "base_line_exec_interval": 86400,
        "cd_model_frequency": 604800,
        "cd_execution_frequency": 600,
        "data_retention": 0,
        "id": "534da46c820cb9f74a0d3de6"
    }
***

### Get Global Activation Code

The Global Activation Code is the transient activation code that can be used to activate devices Account wise.
It has 1 hour duration and is renewed automatically when it expires, or can be also renewed explicitely if necessary.

|Param|Type|Description         |Value    |
|-----|:--:|--------------------|---------|
|Authorization|HTTP Header|Access Token|Authorization: Bearer 23094823424y2i3uy4i2u3y4i2i43uy|
|accountId|URL Slug|The ID of an Account|534da46c820cb9f74a0d3de6|

    Request
    GET /accounts/{accountId}/activationcode
    
    Response 200 OK (application/json)
    {
        "activationCode": "CgSVoHee",
        "timeLeft": 1404418861
    }
***

### Renew Global Activation Code

Forces the renewal of the Global Activation Code.

|Param|Type|Description         |Value    |
|-----|:--:|--------------------|---------|
|Authorization|HTTP Header|Access Token|Authorization: Bearer 23094823424y2i3uy4i2u3y4i2i43uy|
|accountId|URL Slug|The ID of an Account|534da46c820cb9f74a0d3de6|

    Request
    PUT /accounts/{accountId}/activationcode/refresh
    
    Response 200 OK (application/json)
    {
        "activationCode": "bBnvBWrT",
        "timeLeft": 1404419896
    }
***

### Update an Account
|Param|Type|Description         |Value    |
|-----|:--:|--------------------|---------|
|Authorization|HTTP Header|Access Token|Authorization: Bearer 23094823424y2i3uy4i2u3y4i2i43uy|
|accountId|URL Slug|The ID of an Account|534da46c820cb9f74a0d3de6|

    Request
    PUT /accounts/{accountId}
    {
        "name": "New Name"
    }
    
    Response 204 NO CONTENT
***

### Generate the API Key for an Account.
This API is used to change the existing API Key with a new one. Important to notice the fact that subsequent messages using the Old API will be rejected.

|Param|Type|Description         |Value    |
|-----|:--:|--------------------|---------|
|Authorization|HTTP Header|Access Token|Authorization: Bearer 23094823424y2i3uy4i2u3y4i2i43uy|
|accountId|URL Slug|The ID of an Account|534da46c820cb9f74a0d3de6|

    Request
    PUT /domains/{accountId}/api_key/refresh

    Response 204 NO CONTENT
***

### Delete an Account.
Deletes an Account and all its data.

|Param|Type|Description         |Value    |
|-----|:--:|--------------------|---------|
|Authorization|HTTP Header|Access Token|Authorization: Bearer 23094823424y2i3uy4i2u3y4i2i43uy|
|accountId|URL Slug|The ID of an Account|534da46c820cb9f74a0d3de6|
    
    Request
    DELETE /domains/{accountId}

    Response 204 NO CONTENT