# Integromat - New Interview Score
![Scenario overview](images/integromat_new_interview_score_scenario_overview.png)
Is used in the intermediate event (Event ID: `e_WaitForInterviewScores`). Whenever a new form was submitted via Google Forms, then the Integromat scenario is triggered and sends a http request to the Camunda instance (hosted on Herokuapp). For that a message is used in Camunda (Message Name: `m_WaitForInterviewScores`)

## Request (made to Camunda)
| Parameter | Value |
|-|-|
| Url | [https://digibp.herokuapp.com/rest/engine/default/message](https://digibp.herokuapp.com/rest/engine/default/message) |
| Method | POST |
| Headers | `Content-Type: application/json` |

### Payload
```
{
  "messageName": "m_WaitForInterviewScores",
  "tenantId": "MI13",
  "processVariables": {
    "motivationScore": { "value": "{{1.columnmotivation}}", "type": "integer" },
    "knowledgeScore": { "value": "{{1.columnknowledge}}", "type": "integer" },
    "englishScore": { "value": "{{1.columnspokenenglish}}", "type": "integer" },
    "potentialScore": { "value": "{{1.columnpotential}}", "type": "integer" }
  },
  "correlationKeys": {
    "email": { "value": "{{1.`columnstudente-mail`}}", "type": "string" }
  }
}
```
### Payload parameters
| Parameter | Explanation | Value to use |
|-|-|-|
| messageName | The name of the message used in Camunda | m_WaitForInterviewScores |
| tenantId | Used to correlate to the correct camunda instance | MI13 |
| processVariables | A list of objects containing the name, value and type of the variable. These values will then be mapped inside the process. | see above |
| correlationKeys | Used to correlate this message call/request to a process instance (the instance only for this student) | email of the student |