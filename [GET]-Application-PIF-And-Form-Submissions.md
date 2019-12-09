## URL:
Application PIF And Form Submissions
```
/apigateway/application_pif_and_form_submissions/get/{mnhApplicationId}

e.g. /apigateway/application_pif_and_form_submissions/get/57104
```

## Other Details:
**NOTE:** <br>
_Applicant form submissions response JSON doesn't include documents. Documents will be served through separate API_
<br><br>
**pifDetails:** <br> 
Applicant PIF Details 
<br><br>
**pifMetadata:** <br>
This represents metadata of pifDetails.
<br><br>
**applicantCustomFormsResponses:** <br> 
Actual form(s) response submissions by applicant. Questions and answers are represented in a format: FormId_SectionId_QuestionId. Eg: 9_2_1_question. Here 9 is FormId, 2 is SectionId and 1 is QuestionId
<br><br>
**customFormsMetadata:** <br>
This represents form fields details by section like SectionId, SectionName, QuestionId, QueText, AnswerType, mandatory etc. Response form is in key-value format. Key: FormId, Value: FormDetails
## Response:
```json
{
  "pifDetails": {
    "personal": {
      "firstName": "Manish",
      "lastName": "Gupta",
      "dob": "1993-01-01",
      "gender": "M",
      "maritalStatus": "Married",
      "nationality": "India",
      "bloodGroup": "A+"
    },
    "family": [
      {
        "relation": "Mother",
        "name": "Revati",
        "dob": "1990-09-03",
        "occupation": "Teacher"
      },
      {
        "relation": "Father",
        "name": "Rajesh",
        "dob": "1985-01-04",
        "occupation": "Accountant"
      }
    ],
    "emergency": [
      {
        "relation": "Uncle",
        "name": "Shahaji",
        "contact": "662525255",
        "email": "ab@mnh.com",
        "address": "Pune"
      },
      {
        "relation": "Brother",
        "name": "Swapnil",
        "contact": "662525255",
        "email": "ab@mnh.com",
        "address": "Kolhapur"
      }
    ],
    "contact": {
      "currentAddress": "A 01 Panchsheel Society Sec 2 Airoli",
      "permanentAddress": "A 01 Panchsheel Society Sec 2 Airoli",
      "email1": "guptman19@mnh.com",
      "email2": null,
      "phone1": "+919892218601",
      "phone2": "+919632082170"
    },
    "identity": {
      "pan_card": {
        "id": "ADSJK4568K",
        "valid_until": "2019-12-04T12:02:01.604Z"
      },
      "passport": {
        "id": "F5441445",
        "valid_until": "2020-10-31T00:00:00.000Z"
      },
      "driving_license": {
        "id": "55515141",
        "valid_until": "2020-08-30T00:00:00.000Z"
      }
    },
    "education": [
      {
        "degree": "B.E. (Electronics and Communications)",
        "institute": "Karnataka University, Dharwad",
        "marks": 0,
        "year": 1995
      },
      {
        "degree": "Oracle Developer; PL/SQL, Forms; Reports Certificate Course",
        "institute": "SQL Star International Ltd.",
        "marks": 0,
        "year": 2000
      }
    ],
    "employment": [
      {
        "company": "ICICI-Lombard GIC Ltd.",
        "fromDate": "2005-05-01T00:00:00.000Z",
        "toDate": "2007-03-31T00:00:00.000Z",
        "designation": "Techno Functional",
        "currentEmployer": false
      },
      {
        "company": "BNP Paribas Bank",
        "fromDate": "2007-08-01T00:00:00.000Z",
        "toDate": "2009-06-30T00:00:00.000Z",
        "designation": "Project Manager",
        "currentEmployer": false
      },
      {
        "company": "HDFC",
        "fromDate": "2008-05-01T00:00:00.000Z",
        "toDate": "2008-09-30T00:00:00.000Z",
        "designation": "Project Manager",
        "currentEmployer": false
      },
      {
        "company": "Axis Bank",
        "fromDate": "2009-03-01T00:00:00.000Z",
        "toDate": "2009-06-30T00:00:00.000Z",
        "designation": "Project Manager",
        "currentEmployer": false
      },
      {
        "company": "Indian Railways, Delhi Division",
        "fromDate": "2003-06-01T00:00:00.000Z",
        "toDate": "2004-11-01T00:00:00.000Z",
        "designation": "",
        "currentEmployer": false
      },
      {
        "company": "Marriott and other Hotels",
        "fromDate": "2017-01-01T00:00:00.000Z",
        "toDate": "2017-08-31T00:00:00.000Z",
        "designation": "Technical Lead",
        "currentEmployer": false
      }
    ]
  },
  "pifMetadata": {
    "07_employment_custom": [],
    "01_personal": [
      {
        "colName": "firstName",
        "visible": true,
        "mandatory": false,
        "colDisplayName": "First Name",
        "restrictedTo": []
      },
      {
        "colName": "lastName",
        "visible": true,
        "mandatory": false,
        "colDisplayName": "Last Name",
        "restrictedTo": []
      },
      {
        "colName": "dob",
        "visible": true,
        "mandatory": false,
        "colDisplayName": "Date Of Birth",
        "restrictedTo": []
      },
      {
        "colName": "gender",
        "visible": true,
        "mandatory": false,
        "colDisplayName": "Gender",
        "restrictedTo": []
      },
      {
        "colName": "maritalStatus",
        "visible": true,
        "mandatory": false,
        "colDisplayName": "Marital Status",
        "restrictedTo": []
      },
      {
        "colName": "nationality",
        "visible": true,
        "mandatory": false,
        "colDisplayName": "Nationality",
        "restrictedTo": []
      },
      {
        "colName": "bloodGroup",
        "visible": true,
        "mandatory": false,
        "colDisplayName": "Boold Group",
        "restrictedTo": []
      }
    ],
    "06_education_custom": [
      {
        "colName": "dfsdsd",
        "colDisplayName": "dfsdsd",
        "visible": true,
        "mandatory": true
      }
    ],
    "04_family": [
      {
        "colName": "relation",
        "visible": true,
        "mandatory": false,
        "colDisplayName": "Relation",
        "restrictedTo": []
      },
      {
        "colName": "name",
        "visible": true,
        "mandatory": false,
        "colDisplayName": "Name",
        "restrictedTo": []
      },
      {
        "colName": "dob",
        "visible": true,
        "mandatory": false,
        "colDisplayName": "Date Of Birth",
        "restrictedTo": []
      },
      {
        "colName": "occupation",
        "visible": true,
        "mandatory": false,
        "colDisplayName": "Occupation",
        "restrictedTo": []
      }
    ],
    "07_employment": [
      {
        "colName": "company",
        "visible": true,
        "mandatory": false,
        "colDisplayName": "Company Name",
        "restrictedTo": []
      },
      {
        "colName": "fromDate",
        "visible": true,
        "mandatory": false,
        "colDisplayName": "Employment Start Date",
        "restrictedTo": []
      },
      {
        "colName": "toDate",
        "visible": true,
        "mandatory": false,
        "colDisplayName": "Employment End Date",
        "restrictedTo": []
      },
      {
        "colName": "designation",
        "visible": true,
        "mandatory": false,
        "colDisplayName": "Designation",
        "restrictedTo": []
      },
      {
        "colName": "currentEmployer",
        "visible": true,
        "mandatory": false,
        "colDisplayName": "Current Employer",
        "restrictedTo": []
      }
    ],
    "06_education": [
      {
        "colName": "degree",
        "visible": true,
        "mandatory": false,
        "colDisplayName": "Degree Name",
        "restrictedTo": []
      },
      {
        "colName": "year",
        "visible": true,
        "mandatory": false,
        "colDisplayName": "Year Of Passing",
        "restrictedTo": []
      },
      {
        "colName": "marks",
        "visible": true,
        "mandatory": false,
        "colDisplayName": "Marks",
        "restrictedTo": []
      },
      {
        "colName": "institute",
        "visible": true,
        "mandatory": false,
        "colDisplayName": "Institute",
        "restrictedTo": []
      }
    ],
    "02_contact": [
      {
        "colName": "currentAddress",
        "visible": true,
        "mandatory": false,
        "colDisplayName": "Current Address",
        "restrictedTo": []
      },
      {
        "colName": "permanentAddress",
        "visible": true,
        "mandatory": false,
        "colDisplayName": "Permanent Address",
        "restrictedTo": []
      },
      {
        "colName": "email1",
        "visible": true,
        "mandatory": false,
        "colDisplayName": "Email1",
        "restrictedTo": []
      },
      {
        "colName": "email2",
        "visible": true,
        "mandatory": false,
        "colDisplayName": "Email2",
        "restrictedTo": []
      },
      {
        "colName": "phone1",
        "visible": true,
        "mandatory": false,
        "colDisplayName": "Phone1",
        "restrictedTo": []
      },
      {
        "colName": "phone2",
        "visible": true,
        "mandatory": false,
        "colDisplayName": "Phone2",
        "restrictedTo": []
      }
    ],
    "05_identity": [
      {
        "colName": "pan_card",
        "visible": true,
        "mandatory": false,
        "colDisplayName": "Pan Card Number",
        "restrictedTo": []
      },
      {
        "colName": "passport",
        "visible": true,
        "mandatory": false,
        "colDisplayName": "Passport Number",
        "restrictedTo": []
      },
      {
        "colName": "driving_license",
        "visible": true,
        "mandatory": false,
        "colDisplayName": "Driving License Number",
        "restrictedTo": []
      }
    ],
    "03_emergency": [
      {
        "colName": "relation",
        "visible": true,
        "mandatory": false,
        "colDisplayName": "Relation",
        "restrictedTo": []
      },
      {
        "colName": "name",
        "visible": true,
        "mandatory": false,
        "colDisplayName": "Name",
        "restrictedTo": []
      },
      {
        "colName": "contact",
        "visible": true,
        "mandatory": true,
        "colDisplayName": "Contact",
        "restrictedTo": []
      },
      {
        "colName": "email",
        "visible": true,
        "mandatory": true,
        "colDisplayName": "Email",
        "restrictedTo": []
      },
      {
        "colName": "address",
        "visible": true,
        "mandatory": false,
        "colDisplayName": "Address",
        "restrictedTo": []
      }
    ]
  },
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
                "https://drive.google.com/file/d/1jtFKCZyFQEPhECcBrJOZcgnTlU0V8p-u/view?usp=sharing"
              ]
            },
            {
              "id": "2",
              "queText": "Fill bgv form",
              "answerType": "attachment",
              "mandatory": false,
              "answerOptions": [
                "https://docs.google.com/document/d/1dcQPa962a0eIYq15QqKhNz9udLCRsj1DVAkGIze4cC0/edit?usp=sharing"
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