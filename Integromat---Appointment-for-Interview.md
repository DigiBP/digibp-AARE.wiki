## Log in: [https://acuityscheduling.com/](https://acuityscheduling.com/)
| username | hernadi.gabor@students.fhnw.ch |
|-|-|
|pass|fhnw2019|

[https://app.acuityscheduling.com/schedule.php?owner=18549485&template=weekly](acuityscheduling)

Automated processes with Integromat.

<img width="630" alt="2019-11-21_10h50_31" src="https://user-images.githubusercontent.com/55827832/69328364-64b8be00-0c4f-11ea-8d3a-d862fe0b6da7.png">

After the precess checked all the documentation from the student. It runs down the qualification decision and if the student partially fulfilled the system sents him an automated e-mail to choose an appointment from the offered appointments. Then both the student and the teacher received an email with a confirmation when and where will be the interview.
[Appointment book](https://app.acuityscheduling.com/schedule.php?owner=18549485&template=weekly)

![Acuity](https://user-images.githubusercontent.com/55827832/69012196-752d1800-0973-11ea-86c0-e70ba1abe25d.png)

## Request (made to Camunda)
| Parameter | Value |
|-|-|
| Url | [https://digibp.herokuapp.com/rest/engine/default/message](https://digibp-aare.herokuapp.com/rest/engine/default/message) |
| Method | POST |
| Headers | `Content-Type: application/json` |

### Payload
```
{
  "messageName": "m_WaitForAppointmentScheduled",
  "correlationKeys": { 
    "email": { "value": "{{4.email}}", "type": "string" }
  }
}
```
### Payload parameters
| Parameter | Explanation | Value to use |
|-|-|-|
| messageName | The name of the message used in Camunda | m_WaitForAppointmentScheduled |
| correlationKeys | Used to correlate this message call/request to a process instance (the instance only for this student) | email of the student |
