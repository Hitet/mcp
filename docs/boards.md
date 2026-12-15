# Whiteboards, flowcharts and sticky notes

[Hitet MCP](../README.md) · [Connection guide](setup.md) · [Argument conventions](../README.md#using-the-json-examples)

Use a whiteboard when the position of an object or the relation between steps matters. For an outline you want to expand by topic, choose a [standalone mind map](mind-maps.md). For tasks that move between lists, choose [Kanban](kanban.md).

[create_board](#create_board) · [add_to_board](#add_to_board)

## create_board

**Draw a decision flowchart**

> Create a left-to-right approval flow. Send approved drafts to publication and return rejected drafts for revision.

```json
{
  "title": "Editorial approval",
  "flowchart": {
    "direction": "LR",
    "nodes": [
      {
        "id": "draft",
        "label": "Draft"
      },
      {
        "id": "review",
        "shape": "decision",
        "label": "Approved?"
      },
      {
        "id": "publish",
        "label": "Publish",
        "shape": "end"
      },
      {
        "id": "revise",
        "label": "Revise"
      }
    ],
    "edges": [
      {
        "from": "draft",
        "to": "review"
      },
      {
        "from": "review",
        "to": "publish",
        "label": "Yes"
      },
      {
        "from": "review",
        "to": "revise",
        "label": "No"
      },
      {
        "from": "revise",
        "to": "review"
      }
    ]
  }
}
```

The result includes a board link. Give each node a unique key and reference it from edges. Automatic layout runs top to bottom unless you choose `LR`. For a blank canvas, send just `title`. For a mixed canvas, use `objects` and `connectors` to control positions.

<details>
<summary>Input fields and accepted values</summary>

Required fields apply within their parent object. `[]` denotes each array item.

| Field | Required | Type or choices | Notes |
| --- | --- | --- | --- |
| `connectors` | No | array of object | Arrows between objects: use your keys from objects, or ids of objects already on the board |
| `connectors[].from` | Yes | string | — |
| `connectors[].label` | No | string | — |
| `connectors[].to` | Yes | string | — |
| `flowchart` | No | object | A flowchart, laid out automatically |
| `flowchart.direction` | No | `TB`, `LR` | Top to bottom (default) or left to right |
| `flowchart.edges` | No | array of object | — |
| `flowchart.edges[].from` | Yes | string | — |
| `flowchart.edges[].label` | No | string | — |
| `flowchart.edges[].to` | Yes | string | — |
| `flowchart.nodes` | Yes | array of object | — |
| `flowchart.nodes[].id` | Yes | string | Your own key for this step, used by edges |
| `flowchart.nodes[].label` | Yes | string | — |
| `flowchart.nodes[].shape` | No | `process`, `decision`, `start`, `end`, `data`, `database`, `note` | Defaults to process |
| `mindmap` | No | string | A mind map as an indented outline: the first line is the centre, then "- " items indented two spaces per level |
| `objects` | No | array of object | Individual objects. Without x and y they are placed in a row. |
| `objects[].fill` | No | string | Hex colour like #ffeb9c |
| `objects[].height` | No | number | — |
| `objects[].id` | No | string | Your own key, used by connectors |
| `objects[].text` | No | string | — |
| `objects[].type` | Yes | `rectangle`, `rounded`, `pill`, `circle`, `diamond`, `triangle`, `hexagon`, `parallelogram`, `cylinder`, `star`, `cloud`, `sticky`, `text`, `card`, `section` | — |
| `objects[].width` | No | number | — |
| `objects[].x` | No | number | — |
| `objects[].y` | No | number | — |
| `stickies` | No | array of object | Sticky notes placed in a grid |
| `stickies[].color` | No | `yellow`, `pink`, `green`, `blue`, `purple`, `orange` | — |
| `stickies[].text` | Yes | string | — |
| `title` | Yes | string | — |
| `workspace_id` | No | string | Defaults to the personal workspace |

</details>

## add_to_board

**Extend a board with notes or shapes**

> Add two review questions to the right of the editorial flow. Leave the diagram in place.

```json
{
  "board_id": "BOARD_ID",
  "stickies": [
    {
      "text": "Who can approve a correction?",
      "color": "yellow"
    },
    {
      "text": "When do we request a second review?",
      "color": "blue"
    }
  ]
}
```

New content goes to the right of existing content. The notes form a grid. For an arrow to an existing shape, read the board first and use the returned object ID. Local keys from a prior request may differ from stored IDs.

```json
{
  "board_id": "BOARD_ID",
  "objects": [
    {
      "id": "proof",
      "type": "rounded",
      "text": "Proofread",
      "x": 0,
      "y": 0,
      "width": 160,
      "height": 80,
      "fill": "#ffeb9c"
    },
    {
      "id": "archive",
      "type": "cylinder",
      "text": "Archive",
      "x": 300,
      "y": 0
    }
  ],
  "connectors": [
    {
      "from": "proof",
      "to": "archive",
      "label": "Final copy"
    }
  ]
}
```

<details>
<summary>Input fields and accepted values</summary>

Required fields apply within their parent object. `[]` denotes each array item.

| Field | Required | Type or choices | Notes |
| --- | --- | --- | --- |
| `board_id` | Yes | string | Board id or its Hitet link |
| `connectors` | No | array of object | Arrows between objects: use your keys from objects, or ids of objects already on the board |
| `connectors[].from` | Yes | string | — |
| `connectors[].label` | No | string | — |
| `connectors[].to` | Yes | string | — |
| `flowchart` | No | object | A flowchart, laid out automatically |
| `flowchart.direction` | No | `TB`, `LR` | Top to bottom (default) or left to right |
| `flowchart.edges` | No | array of object | — |
| `flowchart.edges[].from` | Yes | string | — |
| `flowchart.edges[].label` | No | string | — |
| `flowchart.edges[].to` | Yes | string | — |
| `flowchart.nodes` | Yes | array of object | — |
| `flowchart.nodes[].id` | Yes | string | Your own key for this step, used by edges |
| `flowchart.nodes[].label` | Yes | string | — |
| `flowchart.nodes[].shape` | No | `process`, `decision`, `start`, `end`, `data`, `database`, `note` | Defaults to process |
| `mindmap` | No | string | A mind map as an indented outline: the first line is the centre, then "- " items indented two spaces per level |
| `objects` | No | array of object | Individual objects. Without x and y they are placed in a row. |
| `objects[].fill` | No | string | Hex colour like #ffeb9c |
| `objects[].height` | No | number | — |
| `objects[].id` | No | string | Your own key, used by connectors |
| `objects[].text` | No | string | — |
| `objects[].type` | Yes | `rectangle`, `rounded`, `pill`, `circle`, `diamond`, `triangle`, `hexagon`, `parallelogram`, `cylinder`, `star`, `cloud`, `sticky`, `text`, `card`, `section` | — |
| `objects[].width` | No | number | — |
| `objects[].x` | No | number | — |
| `objects[].y` | No | number | — |
| `stickies` | No | array of object | Sticky notes placed in a grid |
| `stickies[].color` | No | `yellow`, `pink`, `green`, `blue`, `purple`, `orange` | — |
| `stickies[].text` | Yes | string | — |

</details>
