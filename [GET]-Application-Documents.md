## URL:
Application Documents
```
/apigateway/application_documents/get/{mnhApplicationId}

e.g. /apigateway/application_documents/get/57104
```

## Other Details:
Returns a secure public link to download application documents zip file. <br>
Link will be valid for 1 day. <br>
**DocumentMetadata.json** describes documents in the zip file <br>
**Sample Content Of DocumentMetadata.json:**
```json
[
  {
    "docTitle": "PhotoId.png",
    "documentTypeName": "Id Proof",
    "docPath": "forms/22/PhotoId.png",
    "formId": 22,
    "formName": "Candidate background verification"
  },
  {
    "docTitle": "10th_Marksheet.png",
    "documentTypeName": "10th  marksheet",
    "docPath": "forms/25/10th_Marksheet.png",
    "formId": 25,
    "formName": "Candidate Documents"
  },
  {
    "docTitle": "12th_Marksheet.png",
    "documentTypeName": "12th marksheet",
    "docPath": "forms/25/12th_Marksheet.png",
    "formId": 25,
    "formName": "Candidate Documents"
  },
  {
    "docTitle": "Graduation_Marksheet.png",
    "documentTypeName": "Graduation marksheet",
    "docPath": "forms/25/Graduation_Marksheet.png",
    "formId": 25,
    "formName": "Candidate Documents"
  },
  {
    "docTitle": "PG_Marksheet.png",
    "documentTypeName": "P.G. marksheet (If applicable)",
    "docPath": "forms/25/PG_Marksheet.png",
    "formId": 25,
    "formName": "Candidate Documents"
  },
  {
    "docTitle": "Photo  _Id&.png",
    "documentTypeName": "Photo Id",
    "docPath": "forms/25/Photo  _Id&.png",
    "formId": 25,
    "formName": "Candidate Documents"
  },
  {
    "docTitle": "OfferLetter.pdf",
    "documentTypeName": "Offer Letter",
    "docPath": "e37b560e-69ca-4ec7-a855-fbede2f8c052.pdf"
  },
  {
    "docTitle": "Feedback.txt",
    "documentTypeName": "Interview Feedback",
    "docPath": "49a373e6-4f2e-46e3-8917-61bcf5e82c51.txt"
  },
  {
    "docTitle": "25015972_Manish_PLSQL.doc",
    "documentTypeName": "Applicant CV",
    "docPath": "faa0508f-9379-4559-8cde-e36c92f3a05a.doc"
  }
]
```
**NOTE:** <br>
**documentDownloadURL** will be empty if there are no documents found for provided application id.
<br><br>

## Response:
```json
{
  "documentDownloadURL": "https://s3.us-west-2.amazonaws.com/filestore/905_57104.zip?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Date=20191210T123553Z&X-Amz-SignedHeaders=host&X-Amz-Expires=17279&X-Amz-Credential=AKIAJ5RQHW4SUFJ4XHTQ%2F20191210%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Signature=7f53bb1c0d63b75e48f56be94ee345601ca9824149f09869274d619186a6a35d"
}
```