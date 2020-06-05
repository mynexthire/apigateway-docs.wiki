## API Details:
Returns assessments taken by the applicant. <br>

## URL:
```
/apigateway/application_assessment_list/get/{applicationId}

E.g.
/apigateway/application_assessment_list/get/11673
```

## Response:
```json
[
    {
        "id": 218,
        "applicationId": 11673,
        "assessmentTitle": "Automation Tester",
        "assessmentProvider": "mettl",
        "createdDate": "2020-05-26T06:30:54.000+0000",
        "updatedDate": "2020-05-26T06:35:18.000+0000",
        "status": "RESULT_GENERATED",
        "reportRef": "https://s3.us-west-2.amazonaws.com/report_pdfs/218.pdf?X-Amz-Algorithm=AWS4-HMAC-SHA256",
        "result": "Excellent",
        "marksScored": 10.0,
        "maxMarks": 10.0,
        "percentile": 100.0
    }
]
```

**reportRef:** <br>
A secure temporary link to download the report. Will be null if no report available.

**status:** <br>
Possible values: COMPLETED, RESULT_GENERATED
