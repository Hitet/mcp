# Mind maps

[Overview](../README.md) · [Tool reference](tools.md) · [Object properties](../reference/types.md)

Start with a central topic and indent child bullets by two spaces per level. For an exact branch, read the outline and pass the topic ID as parent. An outline on a whiteboard belongs to that board.

## Career roadmap for product analytics

> Create a standalone Hitet mind map titled "Career roadmap for product analytics". Use these branches: Core skills (SQL joins, Cohort analysis); Portfolio (Retention case study, Experiment review); Interviews (Explain assumptions, Present trade-offs). Add a separate Review branch with the question “Which portfolio artifact demonstrates both SQL and communication?”

Check for four first-level branches. "Experiment review" should belong under "Portfolio". Leave the review question open until you have evidence.

[Full recipe](https://github.com/Hitet/mcp-examples/blob/main/career/career-roadmap-for-product-analytics.md)

[create_file](tools.md#create_file)

```json
{
  "kind": "mindmap",
  "title": "Career roadmap for product analytics",
  "content": "Career roadmap for product analytics\n- Core skills\n  - SQL joins\n  - Cohort analysis\n- Portfolio\n  - Retention case study\n  - Experiment review\n- Interviews\n  - Explain assumptions\n  - Present trade-offs",
  "operations": [
    {
      "op": "update",
      "id": "file",
      "props": {
        "layout": "down"
      }
    }
  ]
}
```

[edit_file](tools.md#edit_file)

```json
{
  "id": "MINDMAP_ID",
  "operations": [
    {
      "op": "add",
      "type": "outline",
      "props": {
        "text": "Review\n  Which portfolio artifact demonstrates both SQL and communication?"
      }
    }
  ]
}
```

## Expand a research branch by topic ID

> Read the research map. Locate Mobile under Signup, then add Keyboard and Autofill beneath that exact topic.

When Mobile occurs twice, verify the parent in the outline. Replace TOPIC_ID with the selected node ID.

[Full recipe](https://github.com/Hitet/mcp-examples/blob/main/workflows/expand-a-research-branch-by-topic-id.md)

[get_file](tools.md#get_file)

```json
{
  "id": "MINDMAP_ID",
  "detail": "full"
}
```

[edit_file](tools.md#edit_file)

```json
{
  "id": "MINDMAP_ID",
  "operations": [
    {
      "op": "add",
      "type": "outline",
      "props": {
        "text": "Keyboard\nAutofill"
      },
      "parent": "TOPIC_ID"
    }
  ]
}
```
