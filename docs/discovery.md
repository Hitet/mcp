# Finding files and object types

[Overview](../README.md) · [Tool reference](tools.md) · [Object properties](../reference/types.md)

Use list_files with view recent, favorites, archived or trash. Set kind to bundle for multi-page files. Read the selected page by its own ID. Follow next_cursor on long results. Use discover before adding unfamiliar objects.

## Find a missing project plan

> Search my Hitet docs for launch plan. If nothing matches, try just launch. Show matches and ask me to choose before opening one.

Run the second search only if necessary. Check the file title and matching passage. Archived files are excluded.

[Full recipe](https://github.com/Hitet/mcp-examples/blob/main/workspace/find-a-missing-project-plan.md)

[search](tools.md#search)

```json
{
  "query": "launch plan",
  "kind": "doc"
}
```

[search](tools.md#search)

```json
{
  "query": "launch",
  "kind": "doc"
}
```

[get_file](tools.md#get_file)

```json
{
  "id": "DOC_ID",
  "detail": "full"
}
```

## Inspect an earlier revision

> List the board history and read the version I select without restoring it.

Use a version ID from the list. Compare with the current file before deciding whether to restore.

[Full recipe](https://github.com/Hitet/mcp-examples/blob/main/editor/history.md)

[versions](tools.md#versions)

```json
{
  "id": "BOARD_ID"
}
```

[versions](tools.md#versions)

```json
{
  "id": "BOARD_ID",
  "action": "read",
  "version_id": "VERSION_ID"
}
```
