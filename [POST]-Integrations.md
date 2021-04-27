
* Retrieve data for external integrations
* Maximum request payload is capped at 3 MB
* All Date/DateTime are represented as UNIX EPOCH Seconds. For more info: `https://en.wikipedia.org/wiki/Unix_time`. `https://www.epochconverter.com/`
* Pagination:
  1. limit: Maximum value: 100
  2. offsetToken: Returned in the API response. Can be used to paginate through data. Valid for  24 hours.
  3. hasNext: true in the API response represents there are more records

## URL:
```
/apigateway/v1/{category}/{subCategory}
E.g.: /apigateway/v1/integration/application
```

## Request Payload - Without offsetToken:
```json
{
  "apiId": 626,
  "limit": 10,
  "offsetToken": null,
  "filterDetails": {
    "applicationUpdatedDateFrom": 1493164800,
    "applicationUpdatedDateTo": 1619435022
  }
}
```

## Request Payload - With offsetToken:
```json
{
  "apiId": 626,
  "limit": 10,
  "offsetToken": "eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJvZmZzZXQiOjAsImlzcyI6Im15bmV4dGhpcmUiLCJsaW1pdCI6MiwiZXhwIjoxNjE5NTgzMTkxLCJpYXQiOjE2MTk0OTY3OTF9._mahGPf1-F8AWxu9OxItpoLpx1X-e5dpc_d3FBxVb_g",
  "filterDetails": {
    "applicationUpdatedDateFrom": 1493164800,
    "applicationUpdatedDateTo": 1619435022
  }
}
```

## Response:
```json
{
  "offsetToken": "eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJvZmZzZXQiOjAsImlzcyI6Im15bmV4dGhpcmUiLCJsaW1pdCI6MiwiZXhwIjoxNjE5NTgzMTkxLCJpYXQiOjE2MTk0OTY3OTF9._mahGPf1-F8AWxu9OxItpoLpx1X-e5dpc_d3FBxVb_g",
  "hasNext": true,
  "data": [
    {
      "applicationId": 1,
      "reqId": 3,
      "reqTitle": "AI Developer",
      "stepId": 1001,
      "stepName": "Make Offer",
      "buId": 3,
      "reruiterName": "Joe",
      "recruiterEmail": "joe@mnh.com",
      "createdDate": 1491219244,
      "joiningDate": 1493337600
    },
    {
      "applicationId": 2,
      "reqId": 3,
      "reqTitle": "AI Developer",
      "stepId": 701,
      "stepName": "Source application",
      "buId": 3,
      "reruiterName": "John",
      "recruiterEmail": "john@mnh.com",
      "createdDate": 1491220113,
      "joiningDate": null
    }
  ]
}
```

## Mandatory Fields:
```
apiId
```
