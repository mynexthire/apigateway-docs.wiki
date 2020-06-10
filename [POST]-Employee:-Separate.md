## URL:
```
/apigateway/employee/separate
```

## Request Payload:
```json
{
  "empRefNo": "EMP_IN_PUN_125",
  "separationDate": "2019-12-01",
  "separationComments": "Resigned",
  "unassignCoordinatorRecruiter" : false
}
```

## Response:
```
true/false
```
## Fields:
**unassignCoordinatorRecruiter:** <br> Whether to unassign coordinator/recruiter assignment for requisitions and applications. 

## Mandatory Fields:
```
All fields are mandatory except unassignCoordinatorRecruiter
```