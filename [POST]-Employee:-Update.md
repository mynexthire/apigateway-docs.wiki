## URL:
```
/apigateway/employee/update
```

## Request Payload:
```json
{
  "empRefNo": "EMP_IN_PUN_224",
  "firstName": "Rahul",
  "lastName": "Raut",
  "locationRefNo": "IN_HYD_001",
  "joiningDate": "1995-10-29",
  "buRefNo": "BU_IN_PUN_446",
  "hiringManager": true,
  "updateHiringManager": false,
  "customFields": {
    "skillFamily": "Cloud, AWS"
  },
  "applicationId": 57255
}
```

## Response:
```
true/false
```

## Mandatory Fields:
```
All Fields Are Mandatory Except buRefNo and customFields, applicationId
```