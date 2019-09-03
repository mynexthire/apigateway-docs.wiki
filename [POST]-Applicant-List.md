## URL:
Get applicants updated between fromDate and toDate
```
/apigateway/applicant_list/get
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
    "applicantId": 6371,
    "createdDate": "2019-06-27T06:12:33.000+0000",
    "updatedDate": "2019-08-21T13:23:38.000+0000",
    "email": "abc@gmail.com",
    "firstName": "Hemant Mahendra",
    "lastName": "Vora",
    "mobile1": "+91123456788",
    "mobile2": null,
    "address": "10/3 Dalvi Building, Aarey Road, Goregaon East",
    "country": "India",
    "currentLocation": "Mumbai",
    "currentCompany": "IBM",
    "dob": "1988-04-23",
    "maritalStatus": "Married",
    "gender": "M",
    "permanentAddress": "10/3 Dalvi Building, Aarey Road, Goregaon East",
    "nationality": "IN",
    "currentDesignation": "Sr. Software Engineer"
  }
]
```