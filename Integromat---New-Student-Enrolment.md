# Integromat - New Student Enrolment
![Scenario overview](images/integromat_new_student_enrolment_scenario_overview.png)
Is used as the starting point of our process (Start Event ID: `se_StartEnrolment`).
Whenever a new form was submitted via Google Forms, then the Integromat scenario is triggered and sends a http request to the Camunda instance (hosted on Herokuapp).
For that a message is used in Camunda (Message Name: `m_StartNewEnrolment`)

Link to the Google Forms: [Google Form for new student enrolment](https://docs.google.com/forms/d/e/1FAIpQLSeum_z0WEWnU_Opo8H0I_TiDOVTD-EQ9764GHsJ5OzlwsoaIg/viewform?usp=sf_link)

## Request (made to Camunda)
| Parameter | Value |
|-|-|
| Url | [https://digibp-aare.herokuapp.com/rest/engine/default/message](https://digibp.herokuapp.com/rest/engine/default/message) |
| Method | POST |
| Headers | `Content-Type: application/json` |

### Payload
```
{
  "messageName": "m_StartNewEnrolment",
  "processVariables": {
    "timestamp": { "value": "{{1.columnzeitstempel}}", "type": "string" },
    "email": { "value": "{{1.`columne-mail-adresse`}}", "type": "string" },
    "firstName": { "value": "{{1.columnfirstname}}", "type": "string" },
    "lastName": { "value": "{{1.columnlastname}}", "type": "string" },
    "dateOfBirth": { "value": "{{1.columndateofbirth}}", "type": "string" },
    "street": { "value": "{{1.`columnstreeetincl.number`}}", "type": "string" },
    "zipCode": { "value": "{{1.columnzipcode}}", "type": "string" },
    "state": { "value": "{{1.columnstate}}", "type": "string" },
    "country": { "value": "{{1.columncountry}}", "type": "string" },
    "nationality": { "value": "{{1.columnnationality}}", "type": "string" },
    "startTime": { "value": "{{1.columnstarttime}}", "type": "string" },
    "mode": { "value": "{{1.columnmode}}", "type": "string" },
    "cv": { "value": "{{1.columncv}}", "type": "string" },
    "bachelorsDegree": { "value": "{{1.columnbachelorsdegreeorsimilar}}", "type": "string" },
    "englishProficiency": { "value": "{{1.columnenglishproficiencytofelorsimilar}}", "type": "string" },
    "otherDiplomas": { "value": "{{1.columnotherdiplomasorcertificates}}", "type": "string" }
  }
}
```
### Payload parameters
| Parameter | Explanation | Value to use |
|-|-|-|
| messageName | The name of the message used in Camunda | m_StartNewEnrolment |
| processVariables | A list of objects containing the name, value and type of the variable. These values will then be mapped inside the process. | see above |
