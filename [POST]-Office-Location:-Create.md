_Create Office Location_
## URL:
```
/apigateway/office_location/create
```

## Request Payload:
```json
{
  "address": "Menlo Park, CA 94025, United States",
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

## Response[Id]:
```
9
```

## Mandatory Fields:
```
locationId
address
locationRefNo: employer location reference
office
```
