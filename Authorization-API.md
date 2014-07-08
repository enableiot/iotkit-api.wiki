This API will provide and validate two different tokens that must be used during the device life cycle:

* **Activation code**: Any new device must use an activation code to be able to register it self. Activation codes are valid only once and for limited time.
The activation code  is generated and returned after Device creation.
The activation code is granted and associated to that device, with an expiration of N minutes. After N minutes any attempt to execute activation with that code is invalid. Within that timeframe, a Device can perform registration using that activation code.

* **Device Token**: After a Device is [Activated](https://github.com/enableiot/iotkit-api/wiki/Device-Management#activate-one-device), it is provided with a "Device Token". For subsequent actions (Like [Update a Device](https://github.com/enableiot/iotkit-api/wiki/Device-Management#update-one-device) or [Data Submit](https://github.com/enableiot/iotkit-api/wiki/Data-Submission#submit-data)), the device uses the token to connect to the platform and perform this operations.

# Activation Code Generation flow
[Sequence Diagram](http://haswtsmwg10.ger.corp.intel.com:1086/cgi-bin/cdraw?lz=VUkgLT4gTWFuYWdlbWVudCBBUEk6IFBPU1QgdjEvYXBpL2RldmljZQphY3RpdmF0ZQAdDwoALQ4tPgA7EENyZWF0ZSBuZXcgAEQGSWQoKQAlEUF1dGhvcml6YXRpb24AfgZHZXQgTmV3IEEAcwZpb24gQ29kZSgAPggpAIEJCgAtEQoAPxEtPgAUEjogR2VuZXIAgRcIAIFbB2lvbiBjb2RlICgpADIVU3RvcmFnZToABAVlAIEEEABnEgCCTBMAgUQPCmRlAIEwGwCCURAAeAhTYXYAggUIAII_ES0-VUk6AIJpByArAIFKEABkDACDbA4&s=default)
[Edit](http://haswtsmwg10.ger.corp.intel.com:1086/?lz=VUkgLT4gTWFuYWdlbWVudCBBUEk6IFBPU1QgdjEvYXBpL2RldmljZQphY3RpdmF0ZQAdDwoALQ4tPgA7EENyZWF0ZSBuZXcgAEQGSWQoKQAlEUF1dGhvcml6YXRpb24AfgZHZXQgTmV3IEEAcwZpb24gQ29kZSgAPggpAIEJCgAtEQoAPxEtPgAUEjogR2VuZXIAgRcIAIFbB2lvbiBjb2RlICgpADIVU3RvcmFnZToABAVlAIEEEABnEgCCTBMAgUQPCmRlAIEwGwCCURAAeAhTYXYAggUIAII_ES0-VUk6AIJpByArAIFKEABkDACDbA4&s=default)


#Authorization Flow
For device registration, an Activation Code is required. It must be provided in the Activation Message
For further messages between the device and the platform, the Device Token is required

##Based on REST interface
| Device Activation flow | Update Device flow | Data Submit flow |
|------------------------|--------------------|------------------|
| [Sequence Diagram](http://haswtsmwg10.ger.corp.intel.com:1086/cgi-bin/cdraw?lz=RWRnZSBEZXZpY2UtPk1hbmFnZW1lbnQgQVBJOiBQVVQgL2QAGAVzL3tkaWR9L2FjdGl2YXRpb24gKEEAAgpDb2RlKQoAFgdlIAA7DgoASg4tPkF1dGhvcml6AEIGAGYFR2V0AIEAByBUb2tlbgBCGwAtEQoAPxEtPlN0b3JhZ2UAUwYAgRoPKCkAHhQAgQITVmFsaWQAbgUACjdHZW5lcmF0AIJaCACBVAcAahUAgSkIU2F2ZSgAgX4MAIEZFACDGRIAgjAMCmRlAIISGwCCfRBEUlM6IENyZQCBHQooKQCDIhAtPgCEHQs6IFN1Y2Nlc3MgUmVnaXN0cgCECQZNZXNzYWdlIHsAhCsGX3Rva2VuOiB4eHh9AIEFDACEVg4&s=default) | [Sequence Diagram](http://haswtsmwg10.ger.corp.intel.com:1086/cgi-bin/cdraw?lz=RWRnZSBEZXZpY2UtPk1hbmFnZW1lbnQgQVBJOiBQVVQgL2QAGAVzL3tkaWR9ICgACQZfdG9rZW4sIGxvY2F0aW9uLGNvbXBvbmVudHMsIGF0dHJpYnV0ZXMpCmFjdGl2YXRlIABODgoAXQ4tPkF1dGhvcml6AEkFAHkFVmFsaWRhdGUgVG9rZW4oAEALABsRCgAtES0AgTwRCmRlACYbAIB_EFN0b3JhZ2U6IFNhdgCCGAgAgXQHIGluZm8pAIEwEURSUzoAIQwAEREtPgCCYQsAgQINAIJpDg&s=default) | [Sequence Diagram](http://haswtsmwg10.ger.corp.intel.com:1086/cgi-bin/cdraw?lz=RWRnZSBEZXZpY2UtPkRhdGEgSW5nZXN0aW9uIEFQSTogAA8FU3VibWl0KGFjY2Vzc190b2tlbiwgZGF0YSkKACISLT5NUVRUIEJyb2tlcjogcHVibGlzaCAvc2VydmVyL21ldHJpYy97YWNjb3VudF9pZH0ve2dhdGV3YXlfaWR9CmFjdGl2YXRlIAA8CwoASAstPkF1dGhvcml6YQCBHQpWYWxpZGF0ZSBUb2tlbigpACIPQQCBSAUAgUAMKQpkZQBWFA&s=default) |
| [Edit](http://haswtsmwg10.ger.corp.intel.com:1086/?lz=RWRnZSBEZXZpY2UtPk1hbmFnZW1lbnQgQVBJOiBQVVQgL2QAGAVzL3tkaWR9L2FjdGl2YXRpb24gKEEAAgpDb2RlKQoAFgdlIAA7DgoASg4tPkF1dGhvcml6AEIGAGYFR2V0AIEAByBUb2tlbgBCGwAtEQoAPxEtPlN0b3JhZ2UAUwYAgRoPKCkAHhQAgQITVmFsaWQAbgUACjdHZW5lcmF0AIJaCACBVAcAahUAgSkIU2F2ZSgAgX4MAIEZFACDGRIAgjAMCmRlAIISGwCCfRBEUlM6IENyZQCBHQooKQCDIhAtPgCEHQs6IFN1Y2Nlc3MgUmVnaXN0cgCECQZNZXNzYWdlIHsAhCsGX3Rva2VuOiB4eHh9AIEFDACEVg4&s=default) | [Edit](http://haswtsmwg10.ger.corp.intel.com:1086/?lz=RWRnZSBEZXZpY2UtPk1hbmFnZW1lbnQgQVBJOiBQVVQgL2QAGAVzL3tkaWR9ICgACQZfdG9rZW4sIGxvY2F0aW9uLGNvbXBvbmVudHMsIGF0dHJpYnV0ZXMpCmFjdGl2YXRlIABODgoAXQ4tPkF1dGhvcml6AEkFAHkFVmFsaWRhdGUgVG9rZW4oAEALABsRCgAtES0AgTwRCmRlACYbAIB_EFN0b3JhZ2U6IFNhdgCCGAgAgXQHIGluZm8pAIEwEURSUzoAIQwAEREtPgCCYQsAgQINAIJpDg&s=default) | [Edit](http://haswtsmwg10.ger.corp.intel.com:1086/?lz=RWRnZSBEZXZpY2UtPkRhdGEgSW5nZXN0aW9uIEFQSTogAA8FU3VibWl0KGFjY2Vzc190b2tlbiwgZGF0YSkKACISLT5NUVRUIEJyb2tlcjogcHVibGlzaCAvc2VydmVyL21ldHJpYy97YWNjb3VudF9pZH0ve2dhdGV3YXlfaWR9CmFjdGl2YXRlIAA8CwoASAstPkF1dGhvcml6YQCBHQpWYWxpZGF0ZSBUb2tlbigpACIPQQCBSAUAgUAMKQpkZQBWFA&s=default) |


##Based on MQTT interface
| Device Activation flow | Update Device flow | Data Submit flow |
|------------------------|--------------------|------------------|
| [Sequence Diagram](http://haswtsmwg10.ger.corp.intel.com:1086/cgi-bin/cdraw?lz=cGFydGljaXBhbnQgIkVkZ2UgRGV2aWNlIgoADQ1HYXRld2F5IFNlcgAYBgoAIQstPk1RVFQgQnJva2VyOiBzdWJzY3JpYmUgL2QARwVzL3tkaWR9L2FjdGl2YXRpb25fc3RhdHVzCgALB2UgADYLCgBdDy0-ABIMAEQbIwB5GwBxGSAoAIEMCkNvZGUsIGFwaUtleSkKAIFJCy0-AIFxDzogTmV3IAA7C21lc3NhZ2UKZGUAgT4VAIFfCQCCOQ8AgVoSTWFuYWdlbWVudCBBUEk6IFBVVACBIRxBAIE_CkNvZGUpAIJHCwA8DQoASg4tPkF1dGhvcml6AIF_BgBmBUdldACDdgcgVG9rZW4AggEZAIMtCQA0EQoARhEtPlN0b3JhZ2UAWgYAgSEPKCkAHhQAgQkTVmFsaWQAbgUACjdHZW5lcmF0AIVXCACBWwcAahUAgSkIU2F2ZSgAhTwGAIILBQAQHVJldm9rZShhAIRADACBSRQAg1ASAIJnDACENAwAgksSAIM0EACCUghDcmUAgVAKAIErByBpbmZvKQCDZhFEUlMAIA8AExEAhVsSAIEKGACEVA8AhToSAIgKDHB1Ymxpc2gAh3MhICgAiBYGLCAAgnALLCBhY2NvdW50SWQpAIZYDACGPxAAiDsVAIc8DQCJWAsAh3sbAFg0AIk3DA&s=default) | [Sequence Diagram](http://haswtsmwg10.ger.corp.intel.com:1086/cgi-bin/cdraw?lz=cGFydGljaXBhbnQgIkVkZ2UgRGV2aWNlIgoADQ1HYXRld2F5IFNlcgAYBgoAAw8tPiBNUVRUIEJyb2tlcjogc3Vic2NyaWJlIC9kAEwFcy97ZGlkfS8jCmFjdGl2YXRlACUMCgBwCy0-AD0NADIOICgASQZfdG9rZW4sIGxvY2F0aW9uLGNvbXBvbmVudHMsIGF0dHJpYnV0ZXMpCgCBCwstPgCBOA86IFVwZGF0ZSAAgR0GIG1lc3NhZ2UKZGUAgQ8VAIEwCQCBfw8AgXoSTWFuYWdlbWVudCBBUEk6UFVUAIEHQACCKwoATg0KAFwOLT5BdXRob3JpegCCEAUAeAUgVmFsaQCBYQVUb2tlbgCCMw0pCgAfES0AgS0RAFMRU3RvcmFnZTpTYXYAhCcIAIMPByBpbmZvKQCBBBFEUlMAIA0AEREAgwgSAIJ3DQCBZQ4K&s=default) | [Sequence Diagram](http://haswtsmwg10.ger.corp.intel.com:1086/cgi-bin/cdraw?lz=RWRnZSBEZXZpY2UtPk1RVFQgQnJva2VyOiBkYXRhL21ldHJpYy97ZGlkfSAoZGF0YSwgZAApBV90b2tlbikKYWN0aXZhdGUgADILCgA-Cy0-QXV0aG9yaXphdGlvbiBBUEk6IFZhbGlkYXRlIFRva2VuKCkAIg9BACEFRGF0YSBTdWJtaXQoKQpkZQBVFQ&s=default) |
| [Edit](http://haswtsmwg10.ger.corp.intel.com:1086/?lz=cGFydGljaXBhbnQgIkVkZ2UgRGV2aWNlIgoADQ1HYXRld2F5IFNlcgAYBgoAIQstPk1RVFQgQnJva2VyOiBzdWJzY3JpYmUgL2QARwVzL3tkaWR9L2FjdGl2YXRpb25fc3RhdHVzCgALB2UgADYLCgBdDy0-ABIMAEQbIwB5GwBxGSAoAIEMCkNvZGUsIGFwaUtleSkKAIFJCy0-AIFxDzogTmV3IAA7C21lc3NhZ2UKZGUAgT4VAIFfCQCCOQ8AgVoSTWFuYWdlbWVudCBBUEk6IFBVVACBIRxBAIE_CkNvZGUpAIJHCwA8DQoASg4tPkF1dGhvcml6AIF_BgBmBUdldACDdgcgVG9rZW4AggEZAIMtCQA0EQoARhEtPlN0b3JhZ2UAWgYAgSEPKCkAHhQAgQkTVmFsaWQAbgUACjdHZW5lcmF0AIVXCACBWwcAahUAgSkIU2F2ZSgAhTwGAIILBQAQHVJldm9rZShhAIRADACBSRQAg1ASAIJnDACENAwAgksSAIM0EACCUghDcmUAgVAKAIErByBpbmZvKQCDZhFEUlMAIA8AExEAhVsSAIEKGACEVA8AhToSAIgKDHB1Ymxpc2gAh3MhICgAiBYGLCAAgnALLCBhY2NvdW50SWQpAIZYDACGPxAAiDsVAIc8DQCJWAsAh3sbAFg0AIk3DA&s=default) | [Edit](http://haswtsmwg10.ger.corp.intel.com:1086/?lz=cGFydGljaXBhbnQgIkVkZ2UgRGV2aWNlIgoADQ1HYXRld2F5IFNlcgAYBgoAAw8tPiBNUVRUIEJyb2tlcjogc3Vic2NyaWJlIC9kAEwFcy97ZGlkfS8jCmFjdGl2YXRlACUMCgBwCy0-AD0NADIOICgASQZfdG9rZW4sIGxvY2F0aW9uLGNvbXBvbmVudHMsIGF0dHJpYnV0ZXMpCgCBCwstPgCBOA86IFVwZGF0ZSAAgR0GIG1lc3NhZ2UKZGUAgQ8VAIEwCQCBfw8AgXoSTWFuYWdlbWVudCBBUEk6UFVUAIEHQACCKwoATg0KAFwOLT5BdXRob3JpegCCEAUAeAUgVmFsaQCBYQVUb2tlbgCCMw0pCgAfES0AgS0RAFMRU3RvcmFnZTpTYXYAhCcIAIMPByBpbmZvKQCBBBFEUlMAIA0AEREAgwgSAIJ3DQCBZQ4K&s=default) | [Edit](http://haswtsmwg10.ger.corp.intel.com:1086/?lz=RWRnZSBEZXZpY2UtPk1RVFQgQnJva2VyOiBkYXRhL21ldHJpYy97ZGlkfSAoZGF0YSwgZAApBV90b2tlbikKYWN0aXZhdGUgADILCgA-Cy0-QXV0aG9yaXphdGlvbiBBUEk6IFZhbGlkYXRlIFRva2VuKCkAIg9BACEFRGF0YSBTdWJtaXQoKQpkZQBVFQ&s=default) |

## Token Base Auth Model for UI
After the user login from the UI, a JWT token is returned, which must be used for each request sent to the backend like the following flow:
[Sequence Diagram](http://haswtsmwg10.ger.corp.intel.com:1086/cgi-bin/cdraw?lz=VUktPkJhY2tlbmQ6IFBPU1QvYXV0aC9sb2dpbiB7dXNlcm5hbWU6Li4uLCBwYXNzd29yZDouLi59CgAvBy0tPlVJOiBIVFRQIDIwMCBPSyB7dG9rZW46Li4uSldUfQoAVg1HRVQgL2FwaS9kZXZpY2VzIHthdXRob3JpemF0aW9uOiBCZWFyZXIgSldUAEgeCg&s=default)
[Edit](http://haswtsmwg10.ger.corp.intel.com:1086/?lz=VUktPkJhY2tlbmQ6IFBPU1QvYXV0aC9sb2dpbiB7dXNlcm5hbWU6Li4uLCBwYXNzd29yZDouLi59CgAvBy0tPlVJOiBIVFRQIDIwMCBPSyB7dG9rZW46Li4uSldUfQoAVg1HRVQgL2FwaS9kZXZpY2VzIHthdXRob3JpemF0aW9uOiBCZWFyZXIgSldUAEgeCg&s=default)

The authorization model is based on different Roles and claims. Users are associated to a role, and each role have access to some claims. This is the current routes configuration:

### Routes
| Route | Verb | route id |
|-------|------|----------|
|/api/health|	verbs.GET|	api:public		|
|/api/auth/token|verbs.POST|	api:public		|
|/api/auth/tokenInfo|verbs.GET|	api:public		|
|/api/data/.*|verbs.POST|	data:write		|
|/api/data|	verbs.POST|	data:write		|
|/api/data/search|verbs.POST|	data:search		|
|/api/devices|verbs.POST|	device:write		|
|/api/devices|verbs.PUT|	device:update		|
|/api/devices/search|verbs.POST|	device:search		|
|/api/devices|verbs.GET|	device:read		|
|/api/devices/.*|verbs.GET|	device:read		|
|/api/devices/.*|verbs.PUT|	device:write		|
|/api/devices/.*/activation|		verbs.PUT|	api:public		|
|/api/devices/.*|verbs.DELETE|device:delete		|
|/api/devices/.*/components|		verbs.POST|	component:update	|
|/api/devices/.*/components/.*|	verbs.DELETE|component:delete	|
|/api/domain|	verbs.POST|	domain:write		|
|/api/domain/.*|verbs.PUT|	domain:write		|
|/api/groups|	verbs.GET|	group:read		|
|/api/groups/.*|verbs.GET|	group:read		|
|/api/groups|	verbs.POST|	group:write		|
|/api/groups/.*|verbs.PUT|	group:write		|
|/api/groups/.*|verbs.DELETE|group:write		|
|/api/invites|verbs.GET|	invite:read		|
|/api/invites|verbs.POST|	invite:write		|
|/api/registry|verbs.GET|	registry:read		|
|/api/registry/.*|verbs.GET|	registry:read		|
|/api/rules|	verbs.GET|	rules:read		|
|/api/rules/.*|verbs.GET|	rules:read		|
|/api/rules|	verbs.POST|	rules:write		|
|/api/rules/.*|verbs.PUT|	rules:write		|
|/api/rules/.*|verbs.DELETE|rules:delete		|
|/api/summary/.*|verbs.GET|	summary:read		|
|/api/users|	verbs.GET|	users:search		|
|/api/users|	verbs.POST|	user:write		|
|/api/users/me|verbs.PUT|	user:update		|
|/api/users/.*|verbs.GET|	users:read		|
|/ui/dashboard|verbs.GET|	ui:public|
|/ui/auth/.*|	verbs.GET|	ui:public|
|/ui/auth/.*|	verbs.POST|	ui:public|
|/ui/auth|	verbs.GET|	ui:public|
|/ui/auth/me|	verbs.PUT|	user:update		|
|/ui/logout|	verbs.GET|	ui:public|
|/ui|verbs.GET|	ui:public|
|/ui/static/.*|verbs.GET|	ui:public|

### Routes granted by role

**anon**: Role by default. Request without Authorization Token specified will have this role
* ui:public
* api:public
* user:write* 

**guest**: User with no Domain associated, will have this role
* ui:public
* api:public
* user:update
* domain:write* 

**user**: UI Users, once they are associated with a Domain
* data:search
* data:write
* device:write
* device:search
* device:read
* device:delete
* component:update
* component:delete
* domain:write
* domain:write
* group:read
* group:write
* invite:read
* invite:write
* registry:read
* rules:read
* rules:write
* rules:delete
* summary:read
* users:search
* user:write
* user:update
* users:read
* ui:authenticated
* ui:public
* api:public 

**device**: Clients with a Auth token generated from "Device Activation" API
* data:write
* data:search
* device:read
* device:update

## REST API for get a new Authorization Token (Users)
### Request
**url**: /v1/api/auth/token

**headers**:

* Content-Type: application/json

**body**:

{"username":"user.....@..mail.com","password":"..."}

### Response
**200 OK**
{
    "token": "eyJ0eXAi...."
}

## REST API for Authorization Token validation
This API returns information about token grants. Will return 401 Unauthorized when the token is expired

### Request
**url**: /v1/api/auth/tokeninfo

**headers**:

* Content-Type: application/json
* Authorization: Bearer [authorization token]

### Response
**200 OK**
{
    "header": {
        "typ": "JWT",
        "alg": "RS256"
    },
    "payload": {
        "jti": "4b11b948-1bf6-4527-90f9-6b6d50cf780b",
        "iss": "http://enableiot.com",
        "sub": "testdevice01",
        "exp": "2024-05-09T20:45:28.070Z",
        "scopes": [
            "data:write",
            "data:search",
            "device:read",
            "device:update",
            "device:component:update",
            "device:component:delete",
            "auth:read"
        ],
        "domain": {
            "name": "testaccount1",
            "api_key": "KMgi9eKgqT",
            "public_id": "a45152b3-a1ee-4c91-abd2-795934b8bd9a",
            "healthTimePeriod": 86400,
            "created": 1399927445062,
            "updated": 1399927445062,
            "exec_interval": 500,
            "base_line_exec_interval": 86400,
            "cd_model_frequency": 259200,
            "cd_execution_frequency": 600,
            "data_retention": 2592000,
            "id": "5371329cf8bbad2a27495540"
        }
    }
}

## REST API for Getting Authorization Token Info
This API returns information about authorized user and all associated accounts. Will return 401 Unauthorized when the token is expired

### Request
**url**: /v1/ui/auth/me

**headers**:

* Content-Type: application/json
* Authorization: Bearer [authorization token]

### Response
**200 OK**
{
    "id": "53baa2d88d6a75072e6b1916",
    "accounts": {
        "53baa3098d6a75072e6b191b": {
            "name": "user",
            "role": "admin",
            "healthTimePeriod": 86400
        }
    },
    "email": "user@mail.com",
    "termsAndConditions": true,
    "verified": true
}