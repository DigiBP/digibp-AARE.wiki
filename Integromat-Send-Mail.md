# Integromat - Send Mail
This service will send mails according to the parameters. It is used to send automatic email to the applicant in the following cases:
- to confirm receipt of application
- to request for missing documents
- to call for an interview
- to send acceptance
- to send rejection

To send the email, gmail is used. Email address: st.adm.ch@gmail.com Password: fhnw2019

## Request
| Parameter | Value |
|-|-|
| Url | [https://hook.integromat.com/ssaytnd5j97dvierpldb33q1hx2ygai9](https://hook.integromat.com/ssaytnd5j97dvierpldb33q1hx2ygai9) |
| Method | POST |
| Headers | `Content-Type: application/json`, `Accept: application/json` |
| Payload | `{ "to": <recipient's mail address>, "subject": <subect line>, "message" <mail content> }` |
