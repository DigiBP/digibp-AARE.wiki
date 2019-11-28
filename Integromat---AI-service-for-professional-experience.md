# Integromat - AI service for professional experience
![Scenario overview](images/integromat_ai_service_for_professional_experience_scenario_overview.png)
Is used to process a CV (pdf document) through an AI service.
The certificate is stored within Google Drive, so the url to the document has to be provided.
It will then be loaded and sent to Google Vision to extract the text (via OCR).
This text is then searched for keywords which indicates a professional experiences and if found the variable `professionalExperienceFulfilled` is set to `true`.
The following keywords are searched:
* Informatics
* Life Science
* Data Scientist
* Programmer
* Lab Assistant

## Request
| Parameter | Value |
|-|-|
| Url | [https://hook.integromat.com/2i42nmbf4qiayg9s39ov8v83srdvtunv](https://hook.integromat.com/2i42nmbf4qiayg9s39ov8v83srdvtunv) |
| Method | POST |
| Headers | `Content-Type: application/json`, `Accept: application/json` |
| Payload | `{ "url": <url of english tofel certificate (google drive link)> }` |

## Response
```
{
  "professionalExperienceFulfilled": "{{7.value}}"
}
```
