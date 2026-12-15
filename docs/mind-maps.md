# Create and expand mind maps

[Hitet MCP](../README.md) · [Connection guide](setup.md) · [Argument conventions](../README.md#using-the-json-examples)

A standalone map has addressable topics. An outline drawn with `create_board` lives on a whiteboard. Use the standalone format if you plan to add branches later.

[create_mindmap](#create_mindmap) · [add_to_mindmap](#add_to_mindmap)

## create_mindmap

**Turn an outline into a mind map**

> Map the newsletter launch with Content and Distribution branches. Put Email and RSS under Distribution. Grow the map to the right.

```json
{
  "outline": "Newsletter launch\n- Content\n- Distribution\n  - Email\n  - RSS",
  "layout": "right"
}
```

The first line becomes the central topic and default file name. Use a dash and space per item, with two extra spaces per nesting level. The result includes a map link. The default `map` layout spreads branches to both sides.

<details>
<summary>Input fields and accepted values</summary>

Required fields apply within their parent object. `[]` denotes each array item.

| Field | Required | Type or choices | Notes |
| --- | --- | --- | --- |
| `layout` | No | `map`, `right`, `left`, `down` | map: branches on both sides (default); right, left or down |
| `outline` | Yes | string | — |
| `title` | No | string | Defaults to the central topic |
| `workspace_id` | No | string | Defaults to the personal workspace |

</details>

## add_to_mindmap

**Expand a specific branch**

> Under Email, add a welcome sequence with two messages and a separate deliverability check.

```json
{
  "mindmap_id": "MINDMAP_ID",
  "under": "Email",
  "outline": "- Welcome sequence\n  - Confirm subscription\n  - Send first issue\n- Check deliverability"
}
```

Here the existing parent supplies the root. Omit `under` to add top-level topics. When several branches have the same label, use the topic ID from `get_file`.

<details>
<summary>Input fields and accepted values</summary>

Required fields apply within their parent object. `[]` denotes each array item.

| Field | Required | Type or choices | Notes |
| --- | --- | --- | --- |
| `mindmap_id` | Yes | string | Mind map id or its Hitet link |
| `outline` | Yes | string | One topic per line; indent two spaces per level |
| `under` | No | string | Topic id or exact text; defaults to the central topic |

</details>
