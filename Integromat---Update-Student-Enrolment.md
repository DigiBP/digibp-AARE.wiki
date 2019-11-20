# Integromat - Update Student Enrolment
![Scenario overview](images/integromat_update_student_enrolement_scenario_overview.png)
Is used when missing data of a student are requested. After the student submitted the missing data, a service task (ID: `t_refreshApplicationData`) will make a request to integromat, which fetches the updated data from the google forms (using the `email` parameter for correlation) and returns all the data as a json payload.

## Request
| Parameter | Value |
|-|-|
| Url | [https://hook.integromat.com/jmpc4e0qp54enpo1nigo9m45fsil5y8o](https://hook.integromat.com/jmpc4e0qp54enpo1nigo9m45fsil5y8o) |
| Method | POST |
| Headers | `Content-Type: application/json`, `Accept: application/json` |
| Payload | `{ "email": <email of student> }` |

## Response
```
{
  "timestamp": "{{7.columnzeitstempel}}",
  "firstName": "{{7.columnfirstname}}",
  "lastName": "{{7.columnlastname}}",
  "dateOfBirth": "{{7.columndateofbirth}}",
  "street": "{{7.`columnstreeetincl.number`}}",
  "zipCode": "{{7.columnzipcode}}",
  "state": "{{7.columnstate}}",
  "country": "{{7.columncountry}}",
  "nationality": "{{7.columnnationality}}",
  "startTime": "{{7.columnstarttime}}",
  "mode": "{{7.columnmode}}",
  "cv": "{{7.columncv}}",
  "bachelorsDegree": "{{7.columnbachelorsdegreeorsimilar}}",
  "englishProficiency": "{{7.columnenglishproficiencytofelorsimilar}}",
  "otherDiplomas": "{{7.columnotherdiplomasorcertificates}}"
}
```
