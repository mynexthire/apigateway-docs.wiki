## URL:
Get evaluations updated between fromDate and toDate
```
/apigateway/evaluation_list/get
```

## Request Payload:
```json
{
  "fromDate": "2019-08-16T00:00:00.000+0000",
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
    "evaluationId": 2113,
    "applicationId": 41566,
    "startTime": "2019-08-10T06:30:00.000+0000",
    "endTime": "2019-08-10T07:30:00.000+0000",
    "duration": 60,
    "associatedStepId": 701,
    "title": "Sagar Gite | Sourced | 1235 - jira & tester",
    "createdDate": "2019-07-03T05:45:19.000+0000",
    "updatedDate": "2019-08-21T06:56:16.000+0000",
    "type": "interview",
    "statusId": 9003,
    "interviewLocation": "Mumbai",
    "customFormId": 1,
    "participants": [
      {
        "id": 2661,
        "participantName": "Amol Babar",
        "participantEmail": "Amol.Babar@mnh.com",
        "recommendation": "Cancelled",
        "createdDate": "2019-08-26T11:12:43.000+0000",
        "updatedDate": "2019-08-26T11:15:36.000+0000",
        "customFormsResponse": {
          "1_1_2_question": "Willing to relocate?",
          "1_1_2_answer": "Yes",
          "1_2_1_question": "Last Company?",
          "1_2_1_answer": "MWH"
        }
      }
    ]
  },
  {
    "evaluationId": 2125,
    "applicationId": 41584,
    "startTime": "2019-08-21T13:30:00.000+0000",
    "endTime": "2019-08-21T14:30:00.000+0000",
    "duration": 60,
    "associatedStepId": 701,
    "title": "Hemant Mahendra Vora | Sourced | 709 - Developer",
    "createdDate": "2019-08-21T12:58:40.000+0000",
    "updatedDate": "2019-08-21T12:58:40.000+0000",
    "type": "interview",
    "statusId": 9001,
    "interviewLocation": "Pune",
    "customFormId": 0,
    "participants": [
      {
        "id": 2661,
        "participantName": "Amol Babar",
        "participantEmail": "Amol.Babar@mnh.com",
        "recommendation": "Pending",
        "createdDate": "2019-08-26T11:12:43.000+0000",
        "updatedDate": "2019-08-26T11:15:36.000+0000",
        "customFormsResponse": null
      }
    ]
  }
]
```