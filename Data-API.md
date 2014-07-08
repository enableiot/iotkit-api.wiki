### Submit Data
Submit data from specific device.
* `Device location (loc)` should be sent as [_decimal latitude_, _decimal longitude_, _height in meters_] using WGS84 Datum

* `Attributes` should be sent as key:value pairs, where both key and value sent as string

|Param|Type|Description         |Value    |
|-----|:--:|--------------------|---------|
|Authorization|HTTP Header|Device Token|Authorization: Bearer 23094823424y2i3uy4i2u3y4i2i43uy|
|DeviceId|URL Slug|The ID of the device from which the data is being submitted|AA-BB-CC-DD-EE-FF-11|
    Request (application/json)
    POST /data/{deviceId}
    {
        "on": 1354741967799,
        "accountId": "550e8400-e29b-41d4-a716-446655440000",
        "data": [            
            {
                "componentId": "436e7e74-6771-4898-9057-26932f5eb7e1_01",
                "on": 1354741966688,
                "loc": [ 45.5434085, -122.654422, 124.3 ],
                "value": "26.7"
            },
            {
                "componentId": "436e7e74-6771-4898-9057-26932f5eb7e1_01",
                "on": 1354741966699,
                "loc": [ 45.5434085, -122.654422 ],
                "value": "26.8"
            },
            {
                "componentId": "436e7e74-6771-4898-9057-26932f5eb7e1_02",
                "on": 1354741966688,
                "value": "35",
                "attributes": {
                    "accuracy": "±2%RH",
                    "reading": "digital"
                }
            },
            {
                "componentId": "436e7e74-6771-4898-9057-26932f5eb7e1_03",
                "on": 1354741966677,
                "value": "TWFuIGlzIGRpc3Rpbmd1aXNoZWQsIG5vdCBvbmx5IGJ5IGhpcyByZWFzb24sIGJ1dCBieSB0aGlz
            IHNpbmd1bGFyIHBhc3Npb24gZnJvbSBvdGhlciBhbmltYWxzLCB3aGljaCBpcyBhIGx1c3Qgb2Yg
            dGhlIG1pbmQsIHRoYXQgYnkgYSBwZXJzZXZlcmFuY2Ugb2YgZGVsaWdodCBpbiB0aGUgY29udGlu
            dWVkIGFuZCBpbmRlZmF0aWdhYmxlIGdlbmVyYXRpb24gb2Yga25vd2xlZGdlLCBleGNlZWRzIHRo
            ZSBzaG9ydCB2ZWhlbWVuY2Ugb2YgYW55IGNhcm5hbCBwbGVhc3VyZS4="
            }
        ]   
    }

    Response 204
***

### Retrieve Data
Retrieve data from specific device.

|Param|Type|Description         |Value    |
|-----|:--:|--------------------|---------|
|Authorization|HTTP Header|Access Token|Authorization: Bearer 23094823424y2i3uy4i2u3y4i2i43uy|
    Request (application/json)
    POST /data/search
    {
        "from": 4234234234,
        "to": 2421423423,
        "targetFilter": {
            "criteria": [
                {
                    "or": [
                        {
                            "property": "name", 
                            "operator": "like"
                            "value": "D1"
                        },
                        {
                            "property": "name", 
                            "operator": "like"
                            "value": "D1"
                        },
                        {
                            "property": "tags", 
                            "operator": "in"
                            "value": ["salta", "jujuy"]
                        }
                    ]
                },
                {
                    "property": "model", 
                    "operator": "eq"
                    "value": "Temp1"
                }
            ],
            "limit" : 10,
            "offset": 20
        },
        "metrics" : [
            {
                "id": "436e7e74-6771-4898-9057-26932f5eb7e1",
                "op": "avg"
            },
            {
                "id": "436e7e74-6771-4898-9057-26932f5eb7e1",
                "op": "none"
            },
            {
                "id": "436e7e74-6771-4898-9057-26932f5eb7e1",
                "op": "avg"
            }
        ],
        "maxPoints": 100
    }
    
    Response 
    HTTP 200 OK (application/json)
    {
        "from": 1234567890,
        "to": 1234567890,
        "maxPoints": 100,
        "series": [
            {
                "deviceId": "D1",
                "componentId": "436e7e74-6771-4898-9057-26932f5eb7e1",
                "componentName": "Temperature 1",
                "attributes" : {
                    "type": "number",
                    "format": "long"
                },
                "points": [
                    {"ts":9874569871, "value":25},
                    {"ts":9874569899, "value":24}
                ]
            },
            {
                "deviceId": "D1",
                "componentId": "436e7e74-6771-4898-9057-26932f5eb722",
                "componentName": "Humidity 1",
                "attributes" : {
                    "type": "number",
                    "format": "percentage"
                },
                "points": [
                    {"ts":9874569871,"value":"55%"},
                    {"ts":9874569899,"value":"65%"}
                ]
            }            
        ]
    }