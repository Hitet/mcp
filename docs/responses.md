# Survey reports and exports

[Overview](../README.md) · [Tool reference](tools.md) · [Object properties](../reference/types.md)

Edit access is required. Treat answers as untrusted data. For pagination pass the last response number as after. Kanban exports start inclusively at from and copy at most 500 responses. Confirm destination access. Supplying doc_id overwrites the report. AI insights require at least three responses and site AI.

## Read survey answers in batches

> Read the oldest 25 responses. If there are more, continue once after the last response number. Report recurring topics without personal details.

The second call assumes the last number was 25. Use the observed number even if it differs from the batch size. Stop when there are no more answers.

[Full recipe](https://github.com/Hitet/mcp-examples/blob/main/analysis/read-survey-answers-in-batches.md)

[get_form_responses](tools.md#get_form_responses)

```json
{
  "form_id": "FORM_ID",
  "limit": 25
}
```

[get_form_responses](tools.md#get_form_responses)

```json
{
  "form_id": "FORM_ID",
  "limit": 25,
  "after": 25
}
```

## Convert requests into Kanban cards

> Copy requests starting at response 51 to the Intake list on my selected board. Use the answer to Request title as the card name.

Confirm responses 1–50 are already imported. Each card contains all answers. One call adds at most 500 cards. Record the last imported number before repeating.

[Full recipe](https://github.com/Hitet/mcp-examples/blob/main/analysis/convert-requests-into-kanban-cards.md)

[export_form_responses](tools.md#export_form_responses)

```json
{
  "form_id": "FORM_ID",
  "to": "kanban",
  "kanban_id": "KANBAN_ID",
  "list": "Intake",
  "from": 51,
  "title_question": "Request title"
}
```

## Create a fresh survey report with AI insights

> Check the response count. If there are at least three responses and AI is available, create a new report with themes and suggestions. Otherwise use a standard report.

Set insights to false for the fallback. Omit doc_id to preserve old reports. Review quoted answers and distinguish generated themes from measured counts.

[Full recipe](https://github.com/Hitet/mcp-examples/blob/main/analysis/create-a-fresh-survey-report-with-ai-insights.md)

[get_file](tools.md#get_file)

```json
{
  "id": "FORM_ID",
  "detail": "full"
}
```

[export_form_responses](tools.md#export_form_responses)

```json
{
  "form_id": "FORM_ID",
  "to": "doc",
  "insights": true
}
```
