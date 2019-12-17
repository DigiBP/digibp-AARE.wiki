# Integromat - Update Student Enrolment
![Scenario overview](images/integromat_update_student_enrolement_scenario_overview.png)
Is used when missing document(s) of a student are requested. 
First an email is sent to the student, so that the student can update the document(s).
After the student submitted the missing document(s), the student is asked to send an email to confirm it.

The integromat service is connected to GMail (address: st.adm.ch@gmail.com Password: fhnw2019) and is triggered, when a new mail arrives.
It will then fetch the updated documents (the whole application actually) from Google Forms (using the `email` parameter for correlation)
and sends an http request to the Camunda instance (hosted on Herokuapp). For that a message is used in Camunda (Message Name: `m_WaitForUpdateNotification`)

## Request (made to Camunda)
| Parameter | Value |
|-|-|
| Url | [https://digibp-aare.herokuapp.com/rest/engine/default/message](https://digibp.herokuapp.com/rest/engine/default/message) |
| Method | POST |
| Headers | `Content-Type: application/json` |

### Payload
```
{
  "messageName": "m_WaitForUpdateNotification",
  "processVariables": {
	"timestamp": { "value": "{{3.columnzeitstempel}}", "type": "string" },
    "firstName": { "value": "{{3.columnfirstname}}", "type": "string" },
	"lastName": { "value": "{{3.columnlastname}}", "type": "string" },
	"dateOfBirth": { "value": "{{3.columndateofbirth}}", "type": "string" },
	"street": { "value": "{{3.`columnstreeetincl.number`}}", "type": "string" },
	"zipCode": { "value": "{{3.columnzipcode}}", "type": "string" },
	"state": { "value": "{{3.columnstate}}", "type": "string" },
	"country": { "value": "{{3.columncountry}}", "type": "string" },
	"nationality": { "value": "{{3.columnnationality}}", "type": "string" },
	"startTime": { "value": "{{3.columnstarttime}}", "type": "string" },
	"mode": { "value": "{{3.columnmode}}", "type": "string" },
	"cv": { "value": "{{3.columncv}}", "type": "string" },
	"bachelorsDegree": { "value": "{{3.columnbachelorsdegreeorsimilar}}", "type": "string" },
	"englishProficiency": { "value": "{{3.columnenglishproficiencytofelorsimilar}}", "type": "string" },
	"otherDiplomas": { "value": "{{3.columnotherdiplomasorcertificates}}", "type": "string" }
  },
  "correlationKeys": {
	"email": { "value": "{{3.`columne-mail-adresse`}}", "type": "string" }
  }
}
```

### Payload parameters
| Parameter | Explanation | Value to use |
|-|-|-|
| messageName | The name of the message used in Camunda | m_WaitForUpdateNotification |
| processVariables | A list of objects containing the name, value and type of the variable. These values will then be mapped inside the process. | see above |
| correlationKeys | Used to correlate this message call/request to a process instance (the instance only for this student) | email of the student |
