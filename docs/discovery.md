# Find workspaces and read Hitet files

[Hitet MCP](../README.md) · [Connection guide](setup.md) · [Argument conventions](../README.md#using-the-json-examples)

Start with the workspace when creating a file. For an existing file, start with a link or search. A workspace ID selects a destination for new files. It cannot stand in for a file ID.

[list_workspaces](#list_workspaces) · [list_recent](#list_recent) · [search](#search) · [get_file](#get_file)

## list_workspaces

**Choose where to save new files**

> List the Hitet workspaces where I can create files. Show the names and IDs without creating anything.

```json
{}
```

Use the returned personal, organization or team workspace ID as `workspace_id` on a create call. Omitting it saves to your personal workspace. If two teams have similar names, confirm the ID first.

No arguments are required.

## list_recent

**Resume recent work**

> Show the five Hitet docs I opened or changed most recently.

```json
{
  "kind": "doc",
  "limit": 5
}
```

This follows your recent activity. Remove `kind` to look across all five file types. Pass the selected result to `get_file` to inspect the contents.

<details>
<summary>Input fields and accepted values</summary>

Required fields apply within their parent object. `[]` denotes each array item.

| Field | Required | Type or choices | Notes |
| --- | --- | --- | --- |
| `kind` | No | `board`, `doc`, `mindmap`, `kanban`, `form` | — |
| `limit` | No | number | — |

</details>

## search

**Search titles and file contents**

> Find docs that mention both launch and plan. Show the matching passages.

```json
{
  "query": "launch plan",
  "kind": "doc"
}
```

All query words must match. Word beginnings count, so “plan” can match “planning”. Matches include context from the title or body. Archived and trashed files are excluded. If results are sparse, remove a word or the type filter.

<details>
<summary>Input fields and accepted values</summary>

Required fields apply within their parent object. `[]` denotes each array item.

| Field | Required | Type or choices | Notes |
| --- | --- | --- | --- |
| `kind` | No | `board`, `doc`, `mindmap`, `kanban`, `form` | — |
| `query` | Yes | string | — |

</details>

## get_file

**Read a file by link or ID**

> Read the launch plan at this Hitet link and list unresolved decisions. Leave the file unchanged.

```json
{
  "id": "DOC_ID"
}
```

Docs return Markdown. Boards expose objects, geometry and connectors. Mind maps give an outline and topic IDs. Kanban returns lists and card IDs. Forms expose questions, settings, connections, response count and the public link when available. Use `get_form_responses` for submitted answers.

<details>
<summary>Input fields and accepted values</summary>

Required fields apply within their parent object. `[]` denotes each array item.

| Field | Required | Type or choices | Notes |
| --- | --- | --- | --- |
| `id` | Yes | string | File id or its Hitet link |

</details>
