To make an automated decision, if the applicant fulfills the qualification, the system needs the following parameters.

|Parameter|Description|
|-|-|
|bachelorsDegreeFulfilled|Boolean, indicating if an applicant has a bachelors degree (true) or not (false)|
|grade|Double, the grade for the bachelors degree|
|englishTofelScore|Double, the english tofel score|
|professionalExperienceFulfilled|Boolean, indicating if an applicant has professional experience (true) or not (false)|

Based on these parameters, a decision for three states is made:
1. Fully fulfilled: The applicant is directly accepted
1. Partially fulfilled: The applicant need further evaluation in an interview (fulfills requirements for english, has a bachelors degree but with a grade less than 4.8 but also has professional experience)
1. Not fulfilled: The applicant is directly rejected
