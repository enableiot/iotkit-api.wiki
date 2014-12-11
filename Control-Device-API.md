### Send actuation command
Send actuation command to the device for specific component (actuator)

|Param|Type|Description         |Value    |
|-----|:--:|--------------------|---------|
|Authorization|HTTP Header|Access Token|Authorization: Bearer eyJ0eX...|
|accountId|URL Slug|The ID of an Account|ed6c80f7-1914-4d21-bc26-47d0bb5fdf4d|

	Request
    POST /v1/api/accounts/{accounId}/control
    {
       "commands":
           [
               {
                   "componentId":"775c80a5-3313-2221-9028-47da015fdf51",
                   "parameters":
                       [
                           {
                               "name":"LED",
                               "value":"1"
                           }
                       ]
                }
           ]
    }
    
    Response 200 OK

See the iotkit-agent [README](https://github.com/enableiot/iotkit-agent/blob/master/README.md#8-actuator-request-processing) for more information on how it handles these requests.