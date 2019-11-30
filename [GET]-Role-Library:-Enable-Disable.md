_Enable/Disable Role Library: Disable role library action will delete role library provided that it is not associated with any requsition_

## URL:
```
apigateway/role_library/enable/{roleLibraryId}/{enabled}
```

## Sample Requests:
```json
Enable: apigateway/role_library/enable/40/true
Disable: apigateway/role_library/enable/40/false
```

## Response:
```
true/false
```