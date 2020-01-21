## API Details:
Returns application details by application id

## URL:
```
/apigateway/application_details/get/{applicationId}

E.g.
/apigateway/application_details/get/10520
```

## Response:
```json
{
    "applicantId": 17642,
    "applicantEmail": "guptman19@yahoo.com",
    "applicantCreatedDate": "2019-09-27T15:48:56.988+0000",
    "applicantUpdatedDate": "2019-12-20T12:58:09.813+0000",
    "applicantPIFDetails": {
        "personal": {
            "firstName": "Manish",
            "lastName": "Gupta",
            "dob": "1970-01-01",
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
            "email1": "guptman19@yahoo.com",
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
                "year": 1995,
                "dfsdsd": "asdad"
            },
            {
                "degree": "Oracle Developer; PL/SQL, Forms; Reports Certificate Course",
                "institute": "SQL Star International Ltd.",
                "marks": 0,
                "year": 2000,
                "dfsdsd": "asdasd"
            }
        ],
        "employment": [
            {
                "company": "DCB",
                "fromDate": "2008-03-01T00:00:00.000Z",
                "toDate": "2008-05-01T00:00:00.000Z",
                "designation": "Project Manager",
                "currentEmployer": false
            },
            {
                "company": "ICICI-Lombard GIC Ltd.",
                "fromDate": "2005-05-01T00:00:00.000Z",
                "toDate": "2007-03-31T00:00:00.000Z",
                "designation": "Techno Functional",
                "currentEmployer": false
            },
            {
                "company": "Dauralla Organics Ltd.",
                "fromDate": "2003-01-01T00:00:00.000Z",
                "toDate": "2003-06-01T00:00:00.000Z",
                "designation": "",
                "currentEmployer": false
            },
            {
                "company": "Celcom; Syarikat Takaful",
                "fromDate": "2011-07-01T00:00:00.000Z",
                "toDate": "2012-02-29T00:00:00.000Z",
                "designation": "",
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
                "company": "Minda Industries Ltd.",
                "fromDate": "2001-11-01T00:00:00.000Z",
                "toDate": "2002-12-31T00:00:00.000Z",
                "designation": "",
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
            },
            {
                "company": "Samtel Group of Industries",
                "fromDate": "2000-08-01T00:00:00.000Z",
                "toDate": "2001-10-31T00:00:00.000Z",
                "designation": "",
                "currentEmployer": false
            },
            {
                "company": "HDFC Bank",
                "fromDate": "2008-05-01T00:00:00.000Z",
                "toDate": "2008-07-31T00:00:00.000Z",
                "designation": "",
                "currentEmployer": false
            },
            {
                "company": "SAAS, PAAS.",
                "fromDate": "2017-09-01T00:00:00.000Z",
                "toDate": "2018-01-31T00:00:00.000Z",
                "designation": "Technical Lead",
                "currentEmployer": true
            },
            {
                "company": "Argo Group Insurance Company headquartered",
                "fromDate": "2010-02-01T00:00:00.000Z",
                "toDate": "2010-10-31T00:00:00.000Z",
                "designation": "",
                "currentEmployer": false
            }
        ]
    },
    "applicantFirstName": "Manish",
    "applicantLastName": "Gupta",
    "applicantMobile1": "+919892218601",
    "applicantMobile2": "+919632082170",
    "applicantAddress": "A 01 Panchsheel Society Sec 2 Airoli",
    "applicantCurrentLocation": "Navi Mumbai",
    "applicantCurrentCompany": "SAAS, PAAS.",
    "applicantCurrentDesignation": "Technical Lead",
    "applicantDob": "1985-01-01",
    "applicantMaritalStatus": "Married",
    "applicantGender": "M",
    "applicantPermanentAddress": "A 01 Panchsheel Society Sec 2 Airoli",
    "applicantNationality": "IN",
    "applicantEducationDetails": [
        {
            "id": "0",
            "year": "1995",
            "marks": "0.0",
            "institute": "Karnataka University, Dharwad",
            "degree": "B.E. (Electronics and Communications)",
            "universityLocation": "",
            "universityName": "Karnataka University, Dharwad",
            "educationMode": null,
            "level": "-2"
        },
        {
            "id": "0",
            "year": "2000",
            "marks": "0.0",
            "institute": "SQL Star International Ltd.",
            "degree": "Oracle Developer; PL/SQL, Forms; Reports Certificate Course",
            "universityLocation": "",
            "universityName": "SQL Star International Ltd.",
            "educationMode": null,
            "level": "-2"
        }
    ],
    "applicantCVId": 633846,
    "applicantCVFileReference": "faa0508f-9379-4559-8cde-e36c92f3a05a.doc",
    "applicantTotalExperience": 9.0,
    "applicationId": 57104,
    "applicationRequisitionId": 709,
    "applicationStatusId": 8,
    "applicationRecruiterEmployeeId": 10580,
    "applicationCreatedDate": "2019-09-27T15:48:57.350+0000",
    "applicationUpdatedDate": "2020-01-20T09:11:06.327+0000",
    "applicationStepId": 801,
    "applicationJoiningDate": null,
    "applicationSourcerEmployeeId": 1,
    "applicationOnHold": false,
    "applicationJdMatchScore": 0.0,
    "applicationSourceId": 1,
    "applicationSourceCategoryId": 1,
    "applicationSourceName": "Direct Upload",
    "applicationSourceCategory": "Uncategorized",
    "applicationLastStatusChangeDate": "2019-12-04T12:01:42.543+0000",
    "applicationOfferAcceptanceStatus": "Not Generated",
    "applicationOfferAcceptanceComment": null,
    "applicationOfferReleasedDate": null,
    "applicationOfferAcceptanceDate": null,
    "applicationOfferedDate": null,
    "applicationRejectionCode": null,
    "applicationRejectionFromStepId": 0,
    "applicationRejectionReasonCategory": null,
    "applicationScreeningQuesAnsw": {
        "Last company name?": [
            "Smaclify"
        ],
        "Current CTC?": [
            "542425"
        ],
        "exp": [
            "752542"
        ]
    },
    "applicationRelevantExp": 5.5,
    "applicationNoticePeriod": 60,
    "applicationCtcOffered": 4575757,
    "applicationCurrentCtc": 4547274,
    "applicationExpectedCtc": 9404444,
    "applicationUUID": "e61229cd-8f53-48e1-b33b-3958159b12a9",
    "applicationCustomOfferFields": {
        "supernnuation_actual": "0",
        "annual_gross_final": "1499990",
        "variance_for_hsg_subsidy": "7700",
        "nps_adhoc": "3",
        "conveyance": "1600",
        "hra": "15",
        "skill_tag": "java",
        "special_allowance_actual": "17887",
        "medical_allowance": "1250",
        "vp_plan": "147673",
        "nps_adhoc_actual": "3577",
        "variance_v2": "-10",
        "annual_gross_actual": "1476731",
        "vp_stretch": "295346",
        "car_lease_value": "214644",
        "special_allowance_G8_plus": "15",
        "basic_percentage": "30",
        "gratuity_actual": "17171",
        "adhoc_allowance_actual": "32432",
        "grade": "8",
        "company_name": "Majesco Ltd.",
        "annual_car_value": "0",
        "annual_gross": "1353672",
        "monthly_gross_actual": "112806",
        "pf_actual": "51513",
        "gratuity": "1.2",
        "ctc_stretch": "1795348",
        "title": "Mr",
        "annual_fix_compensation": "1500002",
        "adhoc_allowance_final": "32432",
        "basic_actual": "35773",
        "sum_of_fix_components": "69100",
        "lta": "5",
        "housing_loan_subsidy": "0",
        "rm_job_title": "Vice President - HR",
        "lta_actual": "71546",
        "superannuation": "0",
        "insurance_premium": "6100",
        "child_education_allowance": "200",
        "car_value": "0",
        "annual_gross_interim": "1507720",
        "release_manager_name": "Ketan Joshi",
        "lunch_allowance_coupons": "2200",
        "ctc_plan": "1647675",
        "variance": "-7720",
        "housing_loan_subsidy_actual": "0",
        "pf": "3.5999999999999996",
        "hra_actual": "17887",
        "basic_salary": "35773",
        "adhoc_allowance_interim": "32434",
        "adhoc_allowance": "27.200000000000003"
    },
    "applicationFixedSalaryComponent": 5000.0,
    "applicationVariableSalaryComponent": 9000.0,
    "applicationPreferredLocation": "Pune",
    "applicationScreeningCustomFields": {
        "preferred_location": "a"
    },
    "agencyFee": 0,
    "requisitionLocation": "EON Zone, Wing 4, Cluster A, MIDC",
    "positionType": "New"
}
```