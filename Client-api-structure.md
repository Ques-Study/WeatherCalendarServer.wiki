GET


Request: https://HOST/path/to/api/ZONE_CODE?days=DAYS_IN_INT
- ZONE_CODE: aabbbccccc
- DAYS_IN_INT


Result:

success:
status code: 200
{
    weather_of_day: [
        day: 20170801
        weathers: [
            items...
        ]
    ]
}

failure:
status code: STATUS_CODE
{
    message: ERROR_MESSAGE
}

- RESPONSE_CODE: 404
- ERROR_MESSAGE: "No matching ZONE_CODE: \(ZONE_CODE)"

- STATUS_CODE: 503
- ERROR_MESSAGE: "No available weather information for now"