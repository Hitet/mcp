# Documents and pages

[Overview](../README.md) · [Tool reference](tools.md) · [Object properties](../reference/types.md)

Use content for initial Markdown. Append with markdown or edit individual blocks by ID. For existing text, supply the revision returned by get_file. Use page_of to keep a related document beside a board.

## Product requirements document

> Write a Hitet doc called "Product requirements document". Goal: Help new editors publish a first page without a tutorial. Context: A blank editor hides the first useful action. Approach: Offer an editable sample and a blank starting point. Out of scope: Changing the billing funnel. End with these two unchecked review items: A new account can publish and remove a sample without touching another project. Compare first publication and seven-day return rates separately.

Confirm the document treats “Changing the billing funnel” as outside the scope. Leave both review items unchecked until verified.

[Full recipe](https://github.com/Hitet/mcp-examples/blob/main/product/product-requirements-document.md)

[create_file](tools.md#create_file)

```json
{
  "kind": "doc",
  "title": "Product requirements document",
  "content": "## Goal\nHelp new editors publish a first page without a tutorial.\n\n## Context\nA blank editor hides the first useful action.\n\n## Approach\nOffer an editable sample and a blank starting point.\n\n## Out of scope\nChanging the billing funnel"
}
```

[edit_file](tools.md#edit_file)

```json
{
  "id": "DOC_ID",
  "operations": [
    {
      "op": "add",
      "type": "markdown",
      "props": {
        "text": "## Review\n- [ ] A new account can publish and remove a sample without touching another project.\n- [ ] Compare first publication and seven-day return rates separately."
      }
    }
  ]
}
```

## Add project notes as a tab

> Add a notes page to the selected project and put it first.

Read the parent after creation. Replace both page IDs and include every other page before ordering. Stop if the list changed.

[Full recipe](https://github.com/Hitet/mcp-examples/blob/main/editor/pages.md)

[create_file](tools.md#create_file)

```json
{
  "kind": "doc",
  "title": "Project notes",
  "page_of": "PROJECT_ID",
  "content": "## Decisions\n\n## Open questions"
}
```

[get_file](tools.md#get_file)

```json
{
  "id": "PROJECT_ID"
}
```

[manage_file](tools.md#manage_file)

```json
{
  "id": "PROJECT_ID",
  "action": "order_pages",
  "pages": [
    "NOTES_ID",
    "ORIGINAL_PAGE_ID"
  ]
}
```
