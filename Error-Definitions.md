The APIGateway uses HTTP Status codes to reflect a successful or unsuccesful request. 2XX status codes represent a successful request, 4XX/5XX status codes represent an error took place. If you receive an error status code, check the body for an error code and message.

Status Code |	Description |	Most Likely Cause |
|-----------|---------------|---------------------
|2XX	    |Successful Request	|                 |
|400	    |Bad Request	|Invalid/missing data |
|401	    |Unauthorized	|Invalid/missing credentials |
|402        |Payment Requires   |MyNextHire subscription expired|
|404	    |Not Found	        |The resource doesn't exist |
|417        |Expectation Failed |Expected action failed. Eg: API key/secret not generated in MyNextHire|
|429	    |Too Many Requests	|Hit an API rate limit|
|500        |Internal Server Error |Some error occurred on the server. Please contact MyNextHire with requestId|

### Error Response Example:
```json
{
    "timestamp": "2019-09-02T11:26:21.035+0000",
    "status": 400,
    "error": "Bad Request",
    "message": "Header client-id is missing",
    "path": "/apigateway/application_state_change_history_list/get",
    "requestId": "1deaca63-3b37-4fe6-9a57-44868cd0261f"
}
```