The Alert API is a REST Interface for informing alerts to be analyzed and processed by the platform.
 
### Create new Alert

|Param|Type|Description         |Value    |
|-----|:--:|--------------------|---------|
|Authorization|HTTP Header|Access Token|Authorization: Bearer 23094823424y2i3uy4i2u3y4i2i43uy|

    Request
    POST /alerts

    Request
    {
	"msgType": "alertsPush",
	"data": [{
		"accountId": "35548686-35bc-47a3-b137-579fdd496101",
		"alertId": 75,
		"ruleId": 1206,
		"deviceId": "00-00-00-00-a8-9c",
		"alertStatus": "Open",
		"timestamp": 1402580459000,
		"resetTimestamp": 123,
		"resetType": "Automatic",
		"lastUpdateDate": 2934209384029,
		"ruleName": "rule 2 - basic condition new",
		"rulePriority": "Low",
		"naturalLangAlert": "temperature > 17.2",
		"ruleExecutionTimestamp": 1402580459000,
		"conditions": [{
			"conditionSequence": 1,
			"naturalLangCondition": "temperature > 17.2",
			"components": [{
				"componentId": "e5f09130-c70e-4082-9801-49833c853493",
				"objectType": "marula",
				"dataType": "Number",
				"componentName": "GA9c-3-Temp.Sensor",
				"valuePoints": [{
					"timestamp": 1402580459000,
					"value": "21"
				}]
			}]
		}]
	}]
    }