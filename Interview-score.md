To automate the decision, if an applicant is accepted after an interview is evaluated, four parameters are included.

|Parameter|Description|
|-|-|
|motivationScore|Integer (0-10), the motivation the applicant brings in.|
|knowledgeScore|Integer (0-10), the knowledge the application has in terms of IT, life science, mathematics and so on.|
|englishScore|Integer (0-10), how good the applicant can understand and speak english.|
|potentialScore|Integer (0-10), what potential the applicant bring with.|

Based on these parameters, a forumla will calculate the overall interview score:

`interviewScore = (1.5 * motivationScore) + (1.5 * knowledgeScore) + englishScore + potentialScore`

If the `interviewScore` is over or equal to 30, the applicant is accepted. If not, the applicant is rejected.