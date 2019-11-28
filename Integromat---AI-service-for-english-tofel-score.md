# Integromat - AI service for english tofel score
![Scenario overview](images/integromat_ai_service_for_english_tofel_score_scenario_overview.png)
Is used to process a english tofel score certificate or similar document (pdf document) through an AI service.
The certificate is stored within Google Drive, so the url to the document has to be provided.
It will then be loaded and sent to Google Vision to extract the text (via OCR).
Then the text is searched for the keyword `English` and if found, get the associated grade (OCR is capable of reading tables/paragraphs etc.) or else set to `0`.

## Request
| Parameter | Value |
|-|-|
| Url | [https://hook.integromat.com/oum4zryujnaq12ajxciy3m53x5p8212q](https://hook.integromat.com/oum4zryujnaq12ajxciy3m53x5p8212q) |
| Method | POST |
| Headers | `Content-Type: application/json`, `Accept: application/json` |
| Payload | `{ "url": <url of english tofel certificate (google drive link)> }` |

## Response
```
{
  "englishTofelScore": "{{9.value}}"
}
```
