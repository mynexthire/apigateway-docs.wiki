## URL:
```
/apigateway/office_location/update
```

## Request Payload:
```json
{
  "address": "Menlo Park, CA, United States",
  "office": "FacebookHQ",
  "enabled": true,
  "receptionEmail": "admin@fb.com",
  "receptionContactPerson": "David",
  "receptionPhone": "54574485",
  "locationGroupList": [
    "US",
    "onsite"
  ],
  "locationRefNo": "US_CA_04545"
}
```

## Response[boolean]:
```
true/false
```

## Mandatory Fields:
```
address
locationRefNo: employer location reference
office
```