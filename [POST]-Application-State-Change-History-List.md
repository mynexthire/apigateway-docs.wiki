## URL:
Get application state change history where state change date is between fromDate and toDate
```
/apigateway/application_state_change_history_list/get
```

## Request Payload:
```json
{
  "fromDate": "2019-08-15T00:00:00.000+0000",
  "toDate": "2019-08-31T23:59:59.000+0000",
  "pageDetails": {
    "pageNumber": 1
  }
}
```
## Response:
```json
[
  {
    "id": 89739,
    "applicationId": 41416,
    "requisitionId": 732,
    "fromStatus": 11,
    "toStatus": 13,
    "fromStep": 1101,
    "toStep": 1301,
    "statusChangeDate": "2019-08-20T04:35:35.000+0000",
    "comment": "[general] salary",
    "skipped": false
  },
  {
    "id": 89744,
    "applicationId": 41596,
    "requisitionId": 732,
    "fromStatus": 60,
    "toStatus": 7,
    "fromStep": 0,
    "toStep": 701,
    "statusChangeDate": "2019-08-21T12:18:06.000+0000",
    "comment": null,
    "skipped": false
  }
]
```