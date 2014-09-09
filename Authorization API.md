This API will provide and validate two different tokens that must be used during the device life cycle:

* **Activation code**: Any new device must use an activation code to be able to register it self. Activation codes are valid only once and for limited time.
The activation code  is generated and returned after Device creation.
The activation code is granted and associated to that device, with an expiration of N minutes. After N minutes any attempt to execute activation with that code is invalid. Within that timeframe, a Device can perform registration using that activation code.

* **Device Token**: After a Device is [Activated](https://github.com/enableiot/iotkit-agent/wiki/Device-Management#activate-one-device), it is provided with a "Device Token". For subsequent actions (Like [Update a Device](https://github.com/enableiot/iotkit-agent/wiki/Device-Management#update-one-device) or [Data Submit](https://github.com/enableiot/iotkit-agent/wiki/Data-Submission#submit-data)), the device uses the token to connect to the platform and perform this operations.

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
[/api/health | 	verbs.GET | 		api:public	|
|/api/auth/token | 	verbs.POST | 		api:public	|
|/api/auth/tokenInfo |verbs.GET | 		auth:read		|
|/api/data/.* |	verbs.POST | 		data:write	|
|/api/accounts/.*/data/search |                verbs.POST |         data:read     |
|/api/accounts/.*/data/totals |                verbs.GET |          data:read     |
|/api/devices | verbs.POST | 		device:admin	|
|/api/accounts/:accountId/devices | 		verbs.POST | 		device:admin	|
|/api/accounts/:accountId/devices/search | 	verbs.POST | 		device:read	|
|/api/devices | verbs.GET | 		device:read	|
|/api/accounts/:accountId/devices | 		verbs.GET | 		device:read	|
|/api/devices/.* | 	verbs.GET | 		device:read	|
|/api/accounts/:accountId/devices/.* | 		verbs.GET | 		device:read	|
|/api/devices/.* | 	verbs.PUT | 		device:admin	|
|/api/accounts/.*/devices/.* | 	verbs.PUT | device:admin	|
|/api/devices/.*/activation | 	verbs.PUT | 		api:public	|
|/api/accounts/.*/devices/.* | 	verbs.DELETE | 	device:admin	|
|/api/devices/register | verbs.POST | 		api:public	|
|/api/devices/.*/components | 				verbs.POST | 		device:admin	|
|/api/accounts/.*/devices/.*/components | 	verbs.POST | 		device:admin	|
|/api/devices/.*/components/.* | 			verbs.DELETE | 	device:admin	|
|/api/accounts/.*/devices/.*/components/.* | verbs.DELETE | 	device:admin	|
|/api/accounts/.* | verbs.GET | 		account:read	|
|/api/accounts | verbs.POST | 		account:create|
|/api/accounts/.* | verbs.PUT | 		account:admin	|
|/api/accounts/.*/invites/.* | verbs.DELETE | 	account:admin	|
|/api/accounts/.* | verbs.DELETE | 	account:admin	|
|/api/accounts/.* | verbs.DELETE | 	platform:admin|
|/api/accounts/.*/control | 	verbs.POST | device:admin	|
|/api/accounts/.*/activationcode | verbs.GET | account:read	|
|/api/accounts/.*/activationcode/refresh |verbs.PUT |account:read	|
|/api/accounts/.*/api_key/refresh |verbs.PUT |account:admin	|
|/api/accounts/.*/attributes | verbs.PUT | account:write |
|/api/accounts/.*/alerts |verbs.GET |alert:read	|
|/api/accounts/.*/alerts/.* | verbs.GET | alert:read	|
|/api/accounts/.*/alerts | verbs.POST | alert:write	|
|/api/alerts | 	verbs.POST | alert:write	|
|/api/accounts/.*/alerts/.*/reset | verbs.PUT | alert:write	|
|/api/alerts/.*/reset |	verbs.PUT | alert:write	|
|/api/accounts/.*/alerts/.*/status/.* | verbs.PUT | alert:write	|
|/api/accounts/.*/alerts/.*/comments | verbs.POST | alert:write|
|/api/accounts/.*/resets | verbs.POST |	alert:write	|
|/api/resets | verbs.POST |alert:write	|
|/api/accounts/.*/groups | verbs.GET | account:read                 |
|/api/accounts/.*/groups/.* | verbs.GET | account:read              |
|/api/accounts/.*/groups | verbs.POST | account:write               |
|/api/accounts/.*/groups/.* | verbs.PUT | account:write             |
|/api/accounts/.*/groups/.* | verbs.DELETE | account:write          |
|/api/accounts/.*/invites | verbs.GET | account:admin               |
|/api/accounts/.*/invites | verbs.POST | account:admin              |
|/api/invites/.* | verbs.GET | account:read                         |
|/api/invites/.*/status | verbs.PUT | account:read                  |
|/api/accounts/.*/rules | verbs.GET | account:read                  |
|/api/accounts/.*/rules/.* | verbs.GET | account:read               |
|/api/accounts/.*/rules | verbs.POST | account:write                |
|/api/accounts/.*/rules/.* | verbs.PUT | account:write              |
|/api/accounts/.*/rules/.* | verbs.DELETE | account:write           |
|/api/accounts/.*/summary/.* | verbs.GET | account:read             |
|/api/accounts/.*/users | verbs.GET | account:read                  |
|/api/users | verbs.POST | user:create                              |
|/api/users/me | verbs.PUT | user:admin                             |
|/api/accounts/.*/users/me/settings.* | verbs.POST | user:admin     |
|/api/accounts/.*/users/me/settings.* | verbs.PUT | user:admin      |
|/api/accounts/.*/users/me/settings.* | verbs.GET | user:admin      |
|/api/accounts/.*/users/.* | verbs.PUT | user:admin                 |
|/api/users/me/settings.* | verbs.POST | user:admin                 |
|/api/users/me/settings.* | verbs.PUT | user:admin                  |
|/api/users/me/settings.* | verbs.GET | user:admin                  |
|/api/users/.* | verbs.GET | account:read                           |
|/api/users/forgot_password | verbs.POST | api:public               |
|/api/users/forgot_password | verbs.PUT | api:public                |
|/api/users/forgot_password | verbs.GET | api:public                |
|/api/users/activate | verbs.POST | api:public                      |
|/api/users/.* | verbs.PUT | user:admin                             |
|/api/users/.* | verbs.DELETE | user:admin                          |
|/api/accounts/.*/cmpcatalog | verbs.GET | catalog:read             |
|/api/cmpcatalog | verbs.GET | catalog:read                         |
|/api/accounts/.*/cmpcatalog/.* | verbs.GET | catalog:read          |
|/api/cmpcatalog/.* | verbs.GET | catalog:read                      |
|/api/accounts/.*/cmpcatalog | verbs.POST | account:write           |
|/api/accounts/.*/cmpcatalog/.* | verbs.PUT | account:write         |
|/api/accounts/.*/cmpcatalog/.* | verbs.DELETE | account:admin      |
|/ui/dashboard | verbs.GET | ui:public                              |
|/ui/validate | verbs.GET | ui:public                               |
|/ui/auth/.* | verbs.GET | ui:public                                |
|/ui/auth/.* | verbs.POST | ui:public                               |
|/ui/auth | verbs.GET | ui:public                                   |
|/ui/auth/me | verbs.PUT | user:admin                               |
|/ui/auth/me | verbs.DELETE | user:admin                            |
|/ui/logout | verbs.GET | ui:public                                 |
|/ui | verbs.GET | ui:public                                        |
|/ui/static/.* | verbs.GET | ui:public                              |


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
    Response 200 OK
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
            "accounts":[
                {
                    "id":"ab88a214-5b33-46a3-abf9-52ae54f88955",
                    "name":"myaccount"
                }
            ]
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