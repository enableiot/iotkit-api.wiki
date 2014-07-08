### List all Devices
Get a list of all devices for the specified account, with minimal data for each device

|Param|Type|Description         |Value    |
|-----|:--:|--------------------|---------|
|Authorization|HTTP Header|Access Token|Authorization: Bearer 23094823424y2i3uy4i2u3y4i2i43uy|
|accountId|URL Slug|The ID of an Account|534da46c820cb9f74a0d3de6|

	GET /accounts/{accountId}/devices
	
    Response 200 (application/json)    
    [
        { 
            "deviceId": "436e7e74-6771-4898-9057-26932f5eb7e1",
            "gatewayId": "436e7e74-6771-4898-9057-26932f6e27f5",
            "name": "Device #1",  
            "tags": ["Israel", "Tel Aviv"],
            "status": "created",
        },
        { 
            "deviceId": "436e7e74-6771-4898-9057-26932f6e27f5",
            "gatewayId": "436e7e74-6771-4898-9057-26932f5eb7e2",
            "name": "Device #2",  
            "tags": ["US", "Oregon", "Portland"],
            "status": "created",
        },
        { 
            "deviceId": "436e7e74-6771-4898-9057-26932f6e27f5",
            "gatewayId": "436e7e74-6771-4898-9057-26932f5eb7e3",
            "name": "Device #3",  
            "tags": ["US", "California", "Folsom"],
            "status": "created",
        }
    ]
	            
***
### Get one Device
Get full detail for specific device for the specified account.	

|Param|Type|Description         |Value    |
|-----|:--:|--------------------|---------|
|Authorization|HTTP Header|Access Token|Authorization: Bearer 23094823424y2i3uy4i2u3y4i2i43uy|
|accountId|URL Slug|The ID of an Account|534da46c820cb9f74a0d3de6|
|deviceId|URL Slug|The ID of a Device|436e7e74-6771-4898-9057-26932f5eb7e1|

	GET /accounts/{accountId}/devices/{deviceId}

    Response 200 (application/json)
    {
            "deviceId": "685.1.1.1",
            "gatewayId": "685.1.1.1",
            "name": "685.1.1.1",
            "status": "active",
            "created": 1404250013693,
            "components": [
                {
                    "cid": "00000001-0001-0001-0001-000000000001",
                    "name": "Temp.01.1",
                    "type": "temperature.v1.0"
                }
            ]
    }

> For example of actuator types and the supported types see [[Component Catalog]]

***
### Create a Device

Used to create a device. The access token in the header will be used to authenticate the account on the URL for which this operation is being performed.

> Location is optional and only makes sense for stationary devices. It should be sent as [_decimal latitude_, _decimal longitude_, (optional) _height in meters_] using WGS84 Datum.

> Device attributes should be sent as key:value pairs, where both key and value are string

> [Here](https://github.com/enableiot/iotkit-ui/blob/master/public-interface/lib/schema-validator/schemas/device.json) you will find the schema against request body it's being validated

|Param|Type|Description         |Value    |
|-----|:--:|--------------------|---------|
|Authorization|HTTP Header|Access Token|Authorization: Bearer 23094823424y2i3uy4i2u3y4i2i43uy|
|accountId|URL Slug|The ID of an Account|534da46c820cb9f74a0d3de6|

	POST /accounts/{accountId}/devices

	Request (application/json)
	{ 
		"deviceId": "436e7e74-6771-4898-9057-26932f5eb7e1",
		"gatewayId": "23423432-23423423-234234-3242342-423",
		"name": "Device #1",            
		"tags": ["US", "California", "Sacramento"],
		"loc": [ 45.5434085, -122.654422, 124.3 ],
		"attributes": {
			"vendor": "intel",
			"platform": "x86",
			"os": "linux"
		}
	}
    
	Response 201 (CREATED) application/json
	{ 
		"deviceId": "436e7e74-6771-4898-9057-26932f5eb7e1",
		"gatewayId": "23423432-23423423-234234-3242342-423",
		"name": "Device #1",            
		"tags": ["US", "California", "Sacramento"],
		"loc": [ 45.5434085, -122.654422, 124.3 ],
		"created": 1354741966688,
		"status": "created",
		"attributes": {
			"vendor": "intel",
			"platform": "x86",
			"os": "linux"
		}
	}

#### Errors
| Error code | HTTP status code | Rationale |
|------------|------------------|-----------|
| 1409 | 409 | Device already exists |

### Update One Device

Update a single device. The device ID (deviceId) cannot be updated as it is the key. If the device id does not exist, an error will be thrown. The list of components represents the entire list of components for the device.

> [Here](https://github.com/enableiot/iotkit-ui/blob/master/public-interface/lib/schema-validator/schemas/device.json) you will find the schema against request body it's being validated.

|Param|Type|Description         |Value    |
|-----|:--:|--------------------|---------|
|Authorization|HTTP Header|Access Token|Authorization: Bearer 23094823424y2i3uy4i2u3y4i2i43uy|
|accountId|URL Slug|The ID of an Account|534da46c820cb9f74a0d3de6|
|deviceId|URL Slug|The ID of a Device|436e7e74-6771-4898-9057-26932f5eb7e1|

	PUT /accounts/{acountId}/devices/{deviceId}

	Request (application/json)
	{
            "gatewayId": "436e7e74-6771-4898-9057-26932f6e27f5",
            "name": "Device #1",
            "loc": [ 45.5434085, -122.654422, 124.3 ],  
            "tags": ["Israel", "Tel Aviv", "Park Hayarkon"],            
            "attributes": {
                    "vendor": "intel",
                    "platform": "x86",
                    "os": "linux"
            }
         } 

	Response 200 (application/json)
	{
            "gatewayId": "436e7e74-6771-4898-9057-26932f6e27f5",
            "name": "Device #1",
            "loc": [ 45.5434085, -122.654422, 124.3 ],  
            "tags": ["Israel", "Tel Aviv", "Park Hayarkon"],            
            "attributes": {
                    "vendor": "intel",
                    "platform": "x86",
                    "os": "linux"
            }
         } 

> For example of actuator types and the supported types see [[Component Catalog]]

#### Errors
| Error code | HTTP status code | Rationale |
|------------|------------------|-----------|
| 1404 | 404 | Device to be updated does not exist |

### Activate one Device
Activates a specific device for the specified account.

|Param|Type|Description         |Value    |
|-----|:--:|--------------------|---------|
|Authorization|HTTP Header|Access Token|Authorization: Bearer 23094823424y2i3uy4i2u3y4i2i43uy|
|accountId|URL Slug|The ID of an Account|534da46c820cb9f74a0d3de6|
|deviceId|URL Slug|The ID of a Device|436e7e74-6771-4898-9057-26932f5eb7e1|

	PUT /accounts/{acountId}/devices/{deviceId}/activation

	Parameters	    
		deviceId (required)

	Request (application/json)

	{ 
		"activationCode": "ABCD-1234"
	}

	Response 200
        {
                "deviceToken": "...",
                "domainId": "b6699061-e0e6-4eba-9443-6e767fb9a3a4"
        }

#### Errors
| Error code | HTTP status code | Rationale |
|------------|------------------|-----------|
| 1410 | 400 | Invalid activation code |
| 1510 | 500 | Internal server error during activation |

### Delete one Device

Delete a specific device for this account. All data from all time series associated with the device will be deleted.

|Param|Type|Description         |Value    |
|-----|:--:|--------------------|---------|
|Authorization|HTTP Header|Access Token|Authorization: Bearer 23094823424y2i3uy4i2u3y4i2i43uy|
|accountId|URL Slug|The ID of an Account|534da46c820cb9f74a0d3de6|
|deviceId|URL Slug|The ID of a Device|436e7e74-6771-4898-9057-26932f5eb7e1|

	DELETE /accounts/{accountId}/devices/{deviceId}

	Response 204

### Add one Component

Add component to an specific device.

|Param|Type|Description         |Value    |
|-----|:--:|--------------------|---------|
|Authorization|HTTP Header|Access Token|Authorization: Bearer 23094823424y2i3uy4i2u3y4i2i43uy|
|accountId|URL Slug|The ID of an Account|534da46c820cb9f74a0d3de6|
|deviceId|URL Slug|The ID of a Device|436e7e74-6771-4898-9057-26932f5eb7e1|

	POST /accounts/{accountId}/devices/{deviceId}/components

	Request (application/json)
	{ 
		"cid": "436e7e74-6771-4898-9057-26932f5eb7e1",
		"name": "Temperature Sensor 1",
		"type": "temperature.v1"
	}
    
	Response 201 (CREATED) application/json
	{ 
		"cid": "436e7e74-6771-4898-9057-26932f5eb7e1",
		"name": "Temperature Sensor 1",
		"type": "temperature.v1"
	}

#### Errors
| Error code | HTTP status code | Rationale |
|------------|------------------|-----------|
| 1411 | 409 | Component already exists |

### Delete one Component

Delete a specific component for a specific device. All data will be unavailable.

|Param|Type|Description         |Value    |
|-----|:--:|--------------------|---------|
|Authorization|HTTP Header|Access Token|Authorization: Bearer 23094823424y2i3uy4i2u3y4i2i43uy|
|accountId|URL Slug|The ID of an Account|534da46c820cb9f74a0d3de6|
|deviceId|URL Slug|The ID of a Device|436e7e74-6771-4898-9057-26932f5eb7e1|
|cid|URL Slug|The ID of the component to delete|49ef7876-3f59-4370-8045-29dfad853f30|

	DELETE /accounts/{accountId}/devices/{deviceId}/components/{cid}

	Response 204

#### Errors
| Error code | HTTP status code | Rationale |
|------------|------------------|-----------|
| 1404 | 404 | Device not found |
| 1412 | 404 | Component to be deleted does not exist |