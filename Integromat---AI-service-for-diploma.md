# Integromat - AI service for diploma
![Scenario overview](images/integromat_ai_service_for_diploma_scenario_overview.png)
Is used to process a diploma (pdf document) through an AI service.
The diploma is stored within Google Drive, so the url to the document has to be provided.
It will then be loaded and sent to Google Vision to extract the text (via OCR).
This text is then analyzed:
* Search for keyword `Bachelor` and if found set `bachelorsDegreeFulfilled` to `true`.
* Search for `Overall Grade` and if found get the associated grade (OCR is capable of reading tables/paragraphs etc.) or else set to `0`.

## Request
| Parameter | Value |
|-|-|
| Url | [https://hook.integromat.com/tq4rw8kedj96d4pm5wb3rery9pxz5fiz](https://hook.integromat.com/tq4rw8kedj96d4pm5wb3rery9pxz5fiz) |
| Method | POST |
| Headers | `Content-Type: application/json`, `Accept: application/json` |
| Payload | `{ "url": <url of diploma (google drive link)> }` |

## Response
```
{
  "bachelorsDegreeFulfilled": "{{23.value}}",
  "grade": "{{22.value}}"
}
```
