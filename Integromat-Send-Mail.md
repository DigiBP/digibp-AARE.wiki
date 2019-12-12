# Integromat - Send Mail
![Scenario overview](images/integromat_send_mail_scenario_overview.png)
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




## Email Templates:

**1. If all documents including the proof of payment are submitted:**

"Subject : Confirmation of receipt of your admission application

Dear [Applicant],

Thank you for choosing our University.  

We are currently processing your application and will be in contact with you in due course. 

Best regards,

Admission Office"


**2. If there is/are missing document/s including the proof of payment:**

"Subject : Missing document/s 

Dear [Applicant],

Thank you for choosing our University.  

We are unable to process your application because the following document/s is/are missing :

[- list the missing document/s here]

Please submit the missing document/s and confirm by email before the application deadline expires.

Best regards,

Admission Office"

**3. If the applicant qualifies fully:**

"Subject: Your application for admission at our University 

Dear [Applicant],

Congratulations! We are pleased to inform you of your admission to our University [semester]. You will soon be receiving your official letter of admission to the University. Your letter will advise you of important information pertaining to the status of your admission. 

Best regards,

Admission Office"


**4. If the applicant qualifies partially:**

"Subject : Invitation to interview

Dear [Applicant],

Thank you for choosing our University.

As a result of your application for admission to our University, we would like to invite you to an interview. 

Please follow the link below to choose the date and time that suits you best. 

[insert the link here]

Best regards,

Admission Office"


**5. If the applicant does not qualify:**

"Subject: You application for admission at our University

Dear [Applicant],

Thank you for choosing our University. 

After careful consideration of your application, we regret to inform you that we are not able to offer you admission at our University. 

We wish you all the best in your future endeavors.

Best regards,

Admission Office"


