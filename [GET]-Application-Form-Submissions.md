## URL:
Application Form Submissions
```
/apigateway/application_form_submissions/get/{mnhApplicationId}

e.g. /apigateway/application_form_submissions/get/57104
```

## Other Details:
**NOTE:** <br>
_Applicant form submissions response JSON doesn't include documents. Documents will be served through separate API_
<br><br>

**applicantCustomFormsResponses:** <br> 
Actual form(s) response submissions by applicant. Questions and answers are represented in a format: FormId_SectionId_QuestionId. Eg: 9_2_1_question. Here 9 is FormId, 2 is SectionId and 1 is QuestionId
<br><br>
**customFormsMetadata:** <br>
This represents form fields details by section like SectionId, SectionName, QuestionId, QueText, AnswerType, mandatory etc. Response form is in key-value format. Key: FormId, Value: FormDetails
## Response:
```json
{
  "applicantCustomFormsResponses": {
    "9_1_1_question": "Was the process very complicated?",
    "9_1_1_answer": "Yes",
    "9_2_1_question": "Did everything happen on time?",
    "9_2_1_answer": "yes",
    "9_2_2_question": "Scenario to support your feedback",
    "9_2_2_answer": "test",
    "9_2_3_question": "test",
    "9_2_3_answer": "test",
    "9_3_1_question": "qwe",
    "9_3_1_answer": "Yes"
  },
  "customFormsMetadata": {
    "9": {
      "sections": [
        {
          "id": "1",
          "name": "Process Feedback",
          "questions": [
            {
              "id": "1",
              "queText": "Was the process very complicated?",
              "answerType": "radio",
              "mandatory": true,
              "answerOptions": [
                "Yes",
                "No"
              ]
            },
            {
              "id": "2",
              "queText": "Scenario to support your feedback",
              "answerType": "file",
              "mandatory": false,
              "answerOptions": []
            }
          ]
        },
        {
          "id": "2",
          "name": "test",
          "questions": [
            {
              "id": "1",
              "queText": "Did everything happen on time?",
              "answerType": "paragraph",
              "mandatory": false,
              "answerOptions": []
            },
            {
              "id": "2",
              "queText": "Scenario support your feedback",
              "answerType": "paragraph",
              "mandatory": false,
              "answerOptions": []
            },
            {
              "id": "3",
              "queText": "test",
              "answerType": "paragraph",
              "mandatory": true,
              "answerOptions": []
            }
          ]
        },
        {
          "id": "3",
          "name": "sect33",
          "questions": [
            {
              "id": "1",
              "queText": "qwe",
              "answerType": "rating",
              "mandatory": false,
              "answerOptions": []
            }
          ]
        }
      ]
    },
    "22": {
      "sections": [
        {
          "id": "1",
          "name": "Section 1",
          "questions": [
            {
              "id": "1",
              "queText": "Fill the form complete",
              "answerType": "attachment",
              "mandatory": false,
              "answerOptions": [
                "https://drive.google.com/sdsfewtwdsd"
              ]
            },
            {
              "id": "2",
              "queText": "Fill bgv form",
              "answerType": "attachment",
              "mandatory": false,
              "answerOptions": [
                "https://docs.google.com/document/jytuegwrfwe"
              ]
            }
          ]
        }
      ]
    },
    "25": {
      "sections": [
        {
          "id": "1",
          "name": "Section 1",
          "questions": [
            {
              "id": "1",
              "queText": "10th  marksheet",
              "answerType": "file",
              "mandatory": false,
              "answerOptions": []
            },
            {
              "id": "2",
              "queText": "12th marksheet",
              "answerType": "file",
              "mandatory": false,
              "answerOptions": []
            },
            {
              "id": "3",
              "queText": "Graduation marksheet",
              "answerType": "file",
              "mandatory": false,
              "answerOptions": []
            },
            {
              "id": "4",
              "queText": "P.G. marksheet (If applicable)",
              "answerType": "file",
              "mandatory": false,
              "answerOptions": []
            },
            {
              "id": "5",
              "queText": "Training/certification (If any)",
              "answerType": "file",
              "mandatory": false,
              "answerOptions": []
            },
            {
              "id": "6",
              "queText": "Last 3 month salary slip",
              "answerType": "file",
              "mandatory": false,
              "answerOptions": []
            },
            {
              "id": "7",
              "queText": "Photo Id",
              "answerType": "file",
              "mandatory": false,
              "answerOptions": []
            },
            {
              "id": "8",
              "queText": "Photograph",
              "answerType": "file",
              "mandatory": false,
              "answerOptions": []
            },
            {
              "id": "9",
              "queText": "Signature",
              "answerType": "file",
              "mandatory": false,
              "answerOptions": []
            }
          ]
        }
      ]
    },
    "26": {
      "sections": [
        {
          "id": "1",
          "name": "Section1",
          "questions": [
            {
              "id": "1",
              "queText": "Current Company?",
              "answerType": "text",
              "mandatory": true,
              "answerOptions": []
            },
            {
              "id": "2",
              "queText": "Current CTC?",
              "answerType": "number",
              "mandatory": true,
              "answerOptions": []
            }
          ]
        }
      ]
    },
    "27": {
      "sections": [
        {
          "id": "1",
          "name": "Section 1",
          "questions": [
            {
              "id": "1",
              "queText": "SSN",
              "answerType": "text",
              "mandatory": true,
              "answerOptions": []
            },
            {
              "id": "2",
              "queText": "PAN",
              "answerType": "text",
              "mandatory": true,
              "answerOptions": []
            },
            {
              "id": "3",
              "queText": "Marital Status",
              "answerType": "radio",
              "mandatory": true,
              "answerOptions": [
                "UnMarried",
                "Married"
              ]
            }
          ]
        }
      ]
    }
  }
}
```