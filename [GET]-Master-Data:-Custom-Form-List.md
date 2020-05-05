## URL:
Get Custom Form List
```
/apigateway/master_data/custom_form_list/get
```

## Response:
```json
[
  {
    "id": 1,
    "name": "Telephonic Screening Feedback Form",
    "instructions": "All fields are mandatory. Also, I have some more thoughts on what the instructions can be.\n- let's say\n- this\n- this too",
    "privateForm": false,
    "createdDate": "2017-09-07T15:26:24.634+0000",
    "updatedDate": "2019-06-07T07:51:00.705+0000",
    "type": "eval",
    "formFields": {
      "sections": [
        {
          "id": 1,
          "name": "Section 1 lskadalskjd",
          "questions": [
            {
              "id": 1,
              "queText": "Take picture",
              "answerType": "camera",
              "mandatory": true,
              "answerOptions": [
                "something a",
                "something a a",
                "654",
                "something"
              ],
              "order": 1,
              "deleted": false
            },
            {
              "id": 2,
              "queText": "Upload document",
              "answerType": "rating",
              "mandatory": false,
              "answerOptions": [
                "654",
                "654'",
                "564",
                "654654"
              ],
              "order": 2
            }
          ],
          "order": 1,
          "deleted": false
        },
        {
          "id": 2,
          "name": "Section 2 alskjalksjdasd",
          "questions": [
            {
              "id": 1,
              "queText": "Question 1",
              "answerType": "text",
              "mandatory": false,
              "answerOptions": [],
              "order": 1
            },
            {
              "id": 2,
              "queText": "Upload a document",
              "answerType": "file",
              "mandatory": true,
              "answerOptions": [],
              "order": 2
            },
            {
              "id": 3,
              "queText": "Doc Upload Test",
              "answerType": "reference-document",
              "mandatory": false,
              "order": 3,
              "answerOptions": [
                "https://s3-us-west-2.amazonaws.com/smaclifywow.iqa.clientdocs905/generic_store/custom_forms/1_2_3_Book1.xlsx"
              ]
            }
          ],
          "order": 2
        }
      ]
    },
    "enabled": true,
    "stepId": 0,
    "restrictedTo": []
  },
  {
    "id": 2,
    "name": "Eval_Form_2",
    "instructions": "All fields are mandatory",
    "privateForm": true,
    "createdDate": "2017-09-07T15:28:09.193+0000",
    "updatedDate": "2018-12-17T09:58:56.452+0000",
    "type": "eval",
    "formFields": {
      "sections": [
        {
          "id": 1,
          "name": "Section 2",
          "questions": [
            {
              "id": 1,
              "queText": "java",
              "answerType": "radio-inline",
              "mandatory": true,
              "answerOptions": [
                "5454",
                "65656",
                "65565"
              ],
              "order": 1
            },
            {
              "id": 2,
              "queText": "Spring",
              "answerType": "rating",
              "mandatory": true,
              "answerOptions": [],
              "order": 2
            }
          ],
          "order": 1
        },
        {
          "id": 2,
          "name": "Section 2",
          "questions": [
            {
              "id": 1,
              "queText": "resume",
              "answerType": "file",
              "mandatory": false,
              "answerOptions": [],
              "order": 1
            },
            {
              "id": 2,
              "queText": "age?",
              "answerType": "text",
              "mandatory": false,
              "answerOptions": [],
              "order": 2
            }
          ],
          "order": 2
        }
      ]
    },
    "enabled": true,
    "stepId": 0,
    "restrictedTo": []
  }
]
```