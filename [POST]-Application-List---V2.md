## URL:
Get applications updated between fromDate and toDate. Additionally API allows filtering of an offer form custom fields.
```
/apigateway/v2/application_list/get
```

## Request Payload:
```json
{
  "fromDate": "2020-12-02T11:05:00.000+0000",
  "toDate": "2020-12-02T23:59:59.999+0000",
  "pageDetails": {
    "pageNumber": 1
  },
  "filters": {
    "offerCustomFieldsFilter": [
      "salary",
      "Hra",
      "CalculationField",
      "Designation"
    ]
  }
}
```
## Response:
```json
[
  {
    "requisitionStatusId": 3,
    "requisitionId": 1333,
    "buId": 1,
    "statusId": 7,
    "stepId": 701,
    "sourceId": 104,
    "cvId": 621749,
    "jdMatchPercent": 0,
    "associatedPositionId": 0,
    "applicationId": 41601,
    "applicantId": 4567,
    "expectedCtc": 0,
    "currentCtc": 0,
    "noticePeriod": 0,
    "sourcerEmpId": 10635,
    "coordinatorEmpId": 10095,
    "recruiterEmpId": 1,
    "hiringManagerEmpId": 100,
    "buRef": "1",
    "associatedPositionRefNo": null,
    "exitReason": null,
    "requisitionTitle": "java",
    "sourcerEmpReference": null,
    "coordinatorEmpReference": null,
    "hiringManagerEmpReference": null,
    "recruiterEmpReference": "EMP_REF_1",
    "positionType": "New",
    "offerAcceptanceDate": null,
    "offerReleasedDate": null,
    "offerAcceptanceStatus": "Not Generated",
    "screeningCustomFields": "{\"preferred_location\":\"pune\"}",
    "preferredLocation": null,
    "createdDate": "2019-08-29T11:46:58.000+0000",
    "updatedDate": "2019-08-29T11:46:59.000+0000",
    "lastStatusChangeDate": "2019-08-29T11:46:57.000+0000",
    "sourceName": "AMCAT",
    "sourceCategory": "amcat",
    "joiningDate": "2019-09-18T00:00:00.000+0000",
    "offerCustomFields": "{\"Designation\":\"Java Developer\",\"Hra\":\"2020-12-02T12:00:00.000Z\",\"salary\":\"1245245\"}"
  }
]
```