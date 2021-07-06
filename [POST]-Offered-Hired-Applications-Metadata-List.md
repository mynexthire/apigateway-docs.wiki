## API Details:
Get applications metadata list updated between fromDate and toDate.
The additional criteria: Applicant needs to be in Offered/Joined stage OR applicant is Rejected from Offered/Joined stage

**NOTE: Maximum of 7 days data can be requested at a time. Page Size: 300 items**

## URL:
```
/apigateway/application_offered_hired_metadata_list/get
```

## Request Payload:
```json
{
  "fromDate": "2019-12-16T05:30:00",
  "toDate": "2019-12-20T23:59:59",
  "pageNo": 1
}
```
## Response:
```json
[
  {
    "applicationId": 40050,
    "applicationJoiningDate": "2017-03-21",
    "applicationCurrentStepId": 1002,
    "applicationRejectionFromStepId": 0,
    "applicationLastStatusChangeDate": "2017-03-21T08:24:43.000+0000",
    "requisitionStatusId": 5,
    "requisitionId": 839,
    "requisitionLastStatusChangeDate": "2017-04-03T06:55:37.000+0000"
  },
  {
    "applicationId": 40061,
    "applicationJoiningDate": null,
    "applicationCurrentStepId": 1001,
    "applicationRejectionFromStepId": 0,
    "applicationLastStatusChangeDate": "2018-07-23T05:25:32.000+0000",
    "requisitionStatusId": 5,
    "requisitionId": 816,
    "requisitionLastStatusChangeDate": "2018-09-12T04:16:22.000+0000"
  },
  {
    "applicationId": 40125,
    "applicationJoiningDate": "2017-04-24",
    "applicationCurrentStepId": 1101,
    "applicationRejectionFromStepId": 0,
    "applicationLastStatusChangeDate": "2017-04-24T12:10:13.000+0000",
    "requisitionStatusId": 1,
    "requisitionId": 841,
    "requisitionLastStatusChangeDate": "2017-05-06T05:58:01.000+0000"
  },
  {
    "applicationId": 40193,
    "applicationJoiningDate": null,
    "applicationCurrentStepId": 1305,
    "applicationRejectionFromStepId": 1002,
    "applicationLastStatusChangeDate": "2017-06-20T10:28:03.000+0000",
    "requisitionStatusId": 5,
    "requisitionId": 845,
    "requisitionLastStatusChangeDate": "2018-04-30T05:38:18.000+0000"
  }
]
```