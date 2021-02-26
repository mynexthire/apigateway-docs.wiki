# API Details:
* Creates referral application
* Maximum request payload is capped at 3 MB
* _resumeFileName_ should not contain more than one period/dot(.)
* Valid file extensions: doc, docx, rtf, pdf
* Minimum resume file size: 0.5 KB
* Maximum resume file size: 3 MB
* _referralType_ Allowed Values: 1(cold), 2(warm), 3(hot)


## URL:
```
/apigateway/application/employee_referral/create
```

## Request Payload:
```json
{
  "referrerEmail": "sachin@mnh.com",
  "referralType": 2,
  "applicantFirstName": "Rahul",
  "applicantLastName": "Raut",
  "applicantMobileNumber": "1122334455",
  "applicantEmail": "rahul.raut@example.com",
  "requisitionId": 1393,
  "totalExperience": 4.5,
  "applicantResume": {
    "resumeContentAsBase64String": "YmQ2Mjk5NTEtMzgzMy00MjViLWEwNGYtNTY2MzIyMDUzOTdj.........",
    "resumeFileName": "rahul_raut_resume.pdf"
  }
}
```

## Response:
```json
{
  "applicationRequestId": "3a4e19c1-f678-4a7f-bcbe-8cdbdb088350"
}
```

## Mandatory Fields:
```
All Fields Are Mandatory
```