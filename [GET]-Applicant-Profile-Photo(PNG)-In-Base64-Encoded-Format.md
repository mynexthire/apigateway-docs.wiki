## URL:
```
/apigateway/applicant/profile/photo/{applicantId}
```

**applicantId:**
```
Applicant Id
```

## Response[Truncated for brevity]:
```json
{
  "base64EncodedFileContent": "JVBERi0xLjcNCiW1tbW1DQoxIDAgb2JqDQo8PC9UeXBlL0NhdGFsb2cv
   UGFnZX4+DQpzdGFydHhyZWYNCjI2NDAwNQ0KJSVFT0Y="
}
```

**base64EncodedFileContent:**
```
Applicant profile photo byte array encoded as Base64 String. Value will be empty string if profile photo isn't available.
```