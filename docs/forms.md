# Forms and publication

[Overview](../README.md) · [Tool reference](tools.md) · [Object properties](../reference/types.md)

Use conditions with earlier question keys. Keep option IDs when revising existing choices. Check both branches before sharing. Publishing and closing collection are separate actions. Use publish_form only with explicit approval. Resetting a link invalidates the old address.

## Beta feedback survey

> Draft "Beta feedback survey" in Hitet. Require a 1–5 score for “How easy was it to publish your first page?”. Only below 4, ask “What slowed you down?” with Finding the editor, Choosing a template, Sharing the page and Other as single-choice options. Ask everyone “What did you expect to see instead?” as optional text. Keep it unpublished.

Preview scores 3 and 4. Only 3 should reveal “What slowed you down?”. Once responses exist, compare the follow-up count with eligible respondents. Compare low scores with first-session obstacles before expanding.

[Full recipe](https://github.com/Hitet/mcp-examples/blob/main/product/beta-feedback-survey.md)

[create_file](tools.md#create_file)

```json
{
  "kind": "form",
  "title": "Beta feedback survey",
  "operations": [
    {
      "op": "add",
      "type": "scale",
      "props": {
        "title": "How easy was it to publish your first page?",
        "min": 1,
        "max": 5,
        "required": true
      },
      "key": "q0"
    },
    {
      "op": "add",
      "type": "choice",
      "props": {
        "title": "What slowed you down?",
        "options": [
          "Finding the editor",
          "Choosing a template",
          "Sharing the page"
        ],
        "other": true,
        "conditions": [
          {
            "question": "q0",
            "op": "lt",
            "value": "4"
          }
        ]
      },
      "key": "q1"
    },
    {
      "op": "add",
      "type": "long",
      "props": {
        "title": "What did you expect to see instead?"
      },
      "key": "q2"
    }
  ]
}
```

[get_file](tools.md#get_file)

```json
{
  "id": "FORM_ID",
  "detail": "full"
}
```

## Insert a follow-up and revise options safely

> Read my survey. After Channel add a short question for newsletter readers. If Channel currently offers Search and Newsletter, add Referral without removing either.

Stop if the stored choices differ. Options replace the full set. Keep the trigger question before the follow-up.

[Full recipe](https://github.com/Hitet/mcp-examples/blob/main/form-builder/insert-a-follow-up-and-revise-options-safely.md)

[get_file](tools.md#get_file)

```json
{
  "id": "FORM_ID",
  "detail": "full"
}
```

[edit_file](tools.md#edit_file)

```json
{
  "id": "FORM_ID",
  "operations": [
    {
      "op": "add",
      "type": "short",
      "props": {
        "title": "Which newsletter?",
        "conditions": [
          {
            "question": "CHANNEL_ID",
            "op": "is",
            "value": "Newsletter"
          }
        ]
      },
      "key": "q0",
      "place": {
        "near": "CHANNEL_ID",
        "side": "after"
      }
    },
    {
      "op": "update",
      "id": "CHANNEL_ID",
      "props": {
        "options": [
          {
            "id": "SEARCH_ID",
            "label": "Search"
          },
          {
            "id": "NEWSLETTER_ID",
            "label": "Newsletter"
          },
          "Referral"
        ]
      }
    }
  ]
}
```

## Publish an approved form and pause collection later

> Inspect the selected draft and wait for explicit approval before publishing. Return its respondent link. Only pause when I separately request it.

These calls represent separate moments. Verify the audience before publishing. Pausing retains the link. Using the unpublish action takes the form down.

[Full recipe](https://github.com/Hitet/mcp-examples/blob/main/form-builder/publish-an-approved-form-and-pause-collection-later.md)

[get_file](tools.md#get_file)

```json
{
  "id": "FORM_ID",
  "detail": "full"
}
```

[publish_form](tools.md#publish_form)

```json
{
  "action": "publish",
  "form_id": "FORM_ID"
}
```

[edit_file](tools.md#edit_file)

```json
{
  "id": "FORM_ID",
  "operations": [
    {
      "op": "update",
      "id": "file",
      "props": {
        "closedMessage": "Registration is full.",
        "closed": true
      }
    }
  ]
}
```
