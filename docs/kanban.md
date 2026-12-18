# Kanban boards

[Overview](../README.md) · [Tool reference](tools.md) · [Object properties](../reference/types.md)

Adding your own lists replaces the three starter lists during creation. Use a list key as the card parent. On an existing board, address checklist items individually to preserve other entries and assignments.

## Job application tracker

> Create "Job application tracker" in Hitet with lists Saved → Applied → Interview. Put both tasks in Saved with their own checklists. Product analyst at Example Studio: Check time-zone overlap, Tailor portfolio link. Growth analyst at Sample Labs: Review role scope, Prepare cohort example. Add this rule to the first card: Move a role to Applied only after receiving submission confirmation.

Both cards should still be in Saved. Move a role to Applied only after receiving submission confirmation.

[Full recipe](https://github.com/Hitet/mcp-examples/blob/main/career/job-application-tracker.md)

[create_file](tools.md#create_file)

```json
{
  "kind": "kanban",
  "title": "Job application tracker",
  "operations": [
    {
      "op": "add",
      "type": "list",
      "props": {
        "title": "Saved"
      },
      "key": "list0"
    },
    {
      "op": "add",
      "type": "list",
      "props": {
        "title": "Applied"
      },
      "key": "list1"
    },
    {
      "op": "add",
      "type": "list",
      "props": {
        "title": "Interview"
      },
      "key": "list2"
    },
    {
      "op": "add",
      "type": "card",
      "props": {
        "title": "Product analyst at Example Studio",
        "description": "Move a role to Applied only after receiving submission confirmation.",
        "checklist": [
          {
            "text": "Check time-zone overlap"
          },
          {
            "text": "Tailor portfolio link"
          }
        ]
      },
      "parent": "list0"
    },
    {
      "op": "add",
      "type": "card",
      "props": {
        "title": "Growth analyst at Sample Labs",
        "checklist": [
          {
            "text": "Review role scope"
          },
          {
            "text": "Prepare cohort example"
          }
        ]
      },
      "parent": "list0"
    }
  ]
}
```

## Move a task without losing assignments

> Read the launch board. Move the selected card to the top of Review, check Test links and add a new Verify translations item. Preserve current owners and labels.

Use a card ID when titles repeat. Omit members and labels to preserve them. Moving a card does not by itself mark it done.

[Full recipe](https://github.com/Hitet/mcp-examples/blob/main/workflows/move-a-task-without-losing-assignments.md)

[get_file](tools.md#get_file)

```json
{
  "id": "KANBAN_ID",
  "detail": "full"
}
```

[edit_file](tools.md#edit_file)

```json
{
  "id": "KANBAN_ID",
  "operations": [
    {
      "op": "move",
      "id": "CARD_ID",
      "parent": "REVIEW_LIST_ID",
      "place": {
        "side": "first"
      }
    },
    {
      "op": "update",
      "id": "TEST_LINKS_ITEM_ID",
      "props": {
        "done": true
      }
    },
    {
      "op": "add",
      "type": "checklist_item",
      "props": {
        "text": "Verify translations"
      },
      "parent": "CARD_ID"
    }
  ]
}
```
