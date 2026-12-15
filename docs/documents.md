# Write Hitet docs with Markdown

[Hitet MCP](../README.md) · [Connection guide](setup.md) · [Argument conventions](../README.md#using-the-json-examples)

Use a doc for decisions, meeting notes and specifications. Read the latest version before appending to a shared file. These tools create and append content. They do not offer line-by-line editing.

[create_doc](#create_doc) · [append_to_doc](#append_to_doc)

## create_doc

**Create a project brief**

> Create a Hitet doc called Editorial launch with a goal and two unchecked launch tasks.

```json
{
  "title": "Editorial launch",
  "markdown": "## Goal\nPublish the first issue on Friday.\n\n## Launch checklist\n- [ ] Proofread the issue\n- [ ] Test the signup link"
}
```

Hitet converts Markdown into editable content and returns a link. Headings, lists, checklists, block quotes, fenced code blocks, tables and dividers are supported. Omit `markdown` to start empty.

<details>
<summary>Input fields and accepted values</summary>

Required fields apply within their parent object. `[]` denotes each array item.

| Field | Required | Type or choices | Notes |
| --- | --- | --- | --- |
| `markdown` | No | string | — |
| `title` | Yes | string | — |
| `workspace_id` | No | string | Defaults to the personal workspace |

</details>

## append_to_doc

**Append a decision log**

> Add the decision to use a single reviewer to the end of Editorial launch, with a reason.

```json
{
  "doc_id": "DOC_ID",
  "markdown": "## Decision — Review policy\n\nUse one reviewer for the pilot. A second review would delay Friday’s issue."
}
```

The new blocks follow the current content. If a request times out, read the end of the doc before retrying. Repeating an append can duplicate the section.

<details>
<summary>Input fields and accepted values</summary>

Required fields apply within their parent object. `[]` denotes each array item.

| Field | Required | Type or choices | Notes |
| --- | --- | --- | --- |
| `doc_id` | Yes | string | Doc id or its Hitet link |
| `markdown` | Yes | string | — |

</details>
