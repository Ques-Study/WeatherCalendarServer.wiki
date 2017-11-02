## Request
Host: GET https://HOST/path/to/api/:ZONE_CODE/:DATE
- ZONE_CODE: aabbbccccc
- DATE: yyyymmdd


## Response

### Success
status code: 200  
body:
```json
{
	"zCode": 2723067100,
	"weather": {
		"day": 1509580800000,
		"weathers": [{
			"time": 21,
			"temp": 15,
			"pRainfall": 20,
			"sCode": 3,
			"rCode": 0
		}, ...]
	}
}
```

### Failure
status code: STATUS_CODE  

body:
```json
{
    message: ERROR_MESSAGE
}
```

STATUS_CODE: 404  
ERROR_MESSAGE: "No matching weather for ZONE_CODE: " + ZONE_CODE + " and DATE: " + DATE  

STATUS_CODE: 503  
ERROR_MESSAGE: "No available weather information for now"