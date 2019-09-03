## URL:
Get applicant CVs updated between fromDate and toDate
```
/apigateway/applicant_cv_list/get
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
    "cvId": 621790,
    "applicantId": 6380,
    "mnhCVFileReference": "7c02ee9a-8843-4948-80b9-4d40996070a4.pdf",
    "createdDate": "2019-08-21T12:22:01.000+0000",
    "updatedDate": "2019-08-21T12:22:02.000+0000",
    "totalExperience": 2
  },
  {
    "cvId": 621789,
    "applicantId": 6379,
    "mnhCVFileReference": "51cf8ca0-3cf9-4e16-9e90-841fd0a37c52.pdf",
    "createdDate": "2019-08-21T12:21:50.000+0000",
    "updatedDate": "2019-08-21T12:21:51.000+0000",
    "totalExperience": 5
  }
]
```