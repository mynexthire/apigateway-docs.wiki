## URL:
Application Form Submissions
```
/apigateway/custom_form_responses/get
```

## Request Payload:
```json
{
  "applicationId": 57311,
  "customFormIdList": [
    24
  ]
}
```

## Other Details:
**NOTE:** <br>
_Form submissions response JSON doesn't include documents. Documents will be served through separate API_
<br><br>

**evaluationCustomFormsResponses:** <br> 
Actual form(s) response submissions by interviewers. Questions and answers are represented in a format: FormId_SectionId_QuestionId. Eg: 9_2_1_question. Here 9 is FormId, 2 is SectionId and 1 is QuestionId
<br><br>
**customFormsMetadata:** <br>
This represents form fields details by section like SectionId, SectionName, QuestionId, QueText, AnswerType, mandatory etc. Response form is in key-value format. Key: FormId, Value: FormDetails
## Response:
```json
{
  "evaluationCustomFormsResponses": {
    "2404": {
      "hrushikesh@test.com": {
        "24_1_1_question": "Did the candidate research the organization prior to the interview.",
        "24_1_1_answer": "Yes",
        "24_1_2_question": "Organizational Fit.",
        "24_1_2_answer": "Definitely Yes",
        "24_1_3_question": "Joining Time Frame.",
        "24_1_3_answer": "1 month",
        "24_1_4_question": "Is candidate ready to sign the bond.",
        "24_1_4_answer": "Yes",
        "24_1_5_question": "What would you say about candidate's body language/ non-verbal signs",
        "24_1_5_answer": "Positive",
        "24_2_1_question": "How much interest did the candidate show in the position and the organization?",
        "24_2_1_answer": "Not Sure",
        "24_2_2_question": "Did the candidate answer the asked questions clearly and concisely?",
        "24_2_2_answer": "Average",
        "24_2_3_question": "Areas to focus  for the next interviewer",
        "24_2_3_answer": "fvfd",
        "24_2_4_question": "Overall rating",
        "24_2_4_answer": "Definitely No",
        "24_2_5_question": "Would you like to add any other comments or suggestions for candidate.",
        "24_2_5_answer": "test"
      }
    }
  },
  "customFormsMetadata": {
    "24": {
      "sections": [
        {
          "id": "1",
          "name": "Section 1",
          "questions": [
            {
              "id": "1",
              "queText": "Did the candidate research the organization prior to the interview.",
              "answerType": "radio-inline",
              "mandatory": false,
              "answerOptions": [
                "Yes",
                "No"
              ]
            },
            {
              "id": "2",
              "queText": "Organizational Fit.",
              "answerType": "rating",
              "mandatory": false,
              "answerOptions": [
                "0-5"
              ]
            },
            {
              "id": "3",
              "queText": "Joining Time Frame.",
              "answerType": "paragraph",
              "mandatory": false,
              "answerOptions": []
            },
            {
              "id": "4",
              "queText": "Is candidate ready to sign the bond.",
              "answerType": "radio-inline",
              "mandatory": false,
              "answerOptions": [
                "Yes",
                "No"
              ]
            },
            {
              "id": "5",
              "queText": "What would you say about candidate's body language/ non-verbal signs",
              "answerType": "radio-inline",
              "mandatory": false,
              "answerOptions": [
                "Positive",
                "Neutral",
                "Negative"
              ]
            }
          ]
        },
        {
          "id": "2",
          "name": "Section 2",
          "questions": [
            {
              "id": "1",
              "queText": "How much interest did the candidate show in the position and the organization?",
              "answerType": "rating",
              "mandatory": false,
              "answerOptions": [
                "0-5"
              ]
            },
            {
              "id": "2",
              "queText": "Did the candidate answer the asked questions clearly and concisely?",
              "answerType": "radio-inline",
              "mandatory": false,
              "answerOptions": [
                "Good",
                "Average",
                "Poor"
              ]
            },
            {
              "id": "3",
              "queText": "Areas to focus  for the next interviewer",
              "answerType": "paragraph",
              "mandatory": false,
              "answerOptions": []
            },
            {
              "id": "4",
              "queText": "Overall rating",
              "answerType": "rating",
              "mandatory": false,
              "answerOptions": [
                "0-5"
              ]
            },
            {
              "id": "5",
              "queText": "Would you like to add any other comments or suggestions for candidate.",
              "answerType": "paragraph",
              "mandatory": false,
              "answerOptions": []
            }
          ]
        },
        {
          "id": "3",
          "name": "Section 3",
          "questions": []
        }
      ]
    }
  },
  "customFormsResponses": null
}
```