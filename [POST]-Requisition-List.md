## URL:
Get requisitions updated between fromDate and toDate
```
/apigateway/requisition_list/get
```

## Request Payload:
```json
{
  "fromDate": "2019-08-16T00:00:00.000+0000",
  "toDate": "2019-08-31T23:59:59.999+0000",
  "pageDetails": {
    "pageNumber": 1
  }
}
```
## Response:
```json
[
  {
    "requisitionId": 1091,
    "businessUnitId": 176,
    "careerStreamId": 1,
    "jobLevelId": 8,
    "officeLocationId": 45,
    "officeLocationReferenceNo": null,
    "statusId": 3,
    "requisitionTitle": "Java Architect",
    "hireByDate": "2019-11-24T00:00:00.000+0000",
    "ctcBandLowEnd": 800000,
    "ctcBandHighEnd": 1200000,
    "yrsOfExpMin": 3,
    "yrsOfExpMax": 7,
    "closedDate": "2019-08-26T09:07:47.000+0000",
    "createdDate": "2019-08-26T09:04:31.000+0000",
    "activationDate": "2019-08-26T09:07:47.000+0000",
    "updatedDate": "2019-08-26T09:07:47.000+0000",
    "employmentType": "full_time",
    "ctcCurrency": "INR_Annual",
    "positionType": "New",
    "customFields": "{}",
    "hiringManagerEmpId": 74,
    "hiringManagerEmpReferenceNo": "54321",
    "requisitionReferenceNo": null,
    "archiveReason": null,
    "designation": "Java Architect",
    "lastStatusChangeDate": "2019-08-26T09:07:47.000+0000",
    "coordinatorEmployeeId": 59,
    "coordinatorEmpReferenceNo": null,
    "skillFamily": " Java",
    "jobboardDescription": "<h2> Java Architect JD: </h2>",
    "scratchPad": "Notes about requisition",
    "requisitionAge": 317,
    "noPositionsClosed": 3,
    "noPositionsTotal": 5
  }
]
```