## URL:
_Disable action deletes role library provided that it is not associated with any requisition._
```
/apigateway/role_library/enable/{refNo}/{enabled}
```

## Sample Requests:
```json
Enable: apigateway/role_library/enable/IN_PUN_CD_001/true
Disable: apigateway/role_library/enable/IN_PUN_CD_001/false
```

## Response:
```
true/false
```