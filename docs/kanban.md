# Kanban boards, cards and checklists

[Hitet MCP](../README.md) · [Connection guide](setup.md) · [Argument conventions](../README.md#using-the-json-examples)

Use a Kanban file for work that changes status. The examples below follow a single issue from planning to publication. Replace the sample dates before scheduling work.

[create_kanban](#create_kanban) · [add_kanban_cards](#add_kanban_cards) · [update_kanban_card](#update_kanban_card)

## create_kanban

**Create a publishing pipeline**

> Make a Kanban board for the first issue. Add a writing task to Backlog, then empty Review and Published lists.

```json
{
  "title": "Issue 01",
  "lists": [
    {
      "title": "Backlog",
      "cards": [
        {
          "title": "Write introduction",
          "checklist": [
            "Draft opening",
            "Verify quotes"
          ]
        }
      ]
    },
    {
      "title": "Review"
    },
    {
      "title": "Published"
    }
  ]
}
```

The result includes a Kanban link. Without `lists`, Hitet creates To do, In progress and Done. Each nested card belongs to its enclosing list.

<details>
<summary>Input fields and accepted values</summary>

Required fields apply within their parent object. `[]` denotes each array item.

| Field | Required | Type or choices | Notes |
| --- | --- | --- | --- |
| `lists` | No | array of object | — |
| `lists[].cards` | No | array of object | — |
| `lists[].cards[].checklist` | No | array of string | — |
| `lists[].cards[].description` | No | string | — |
| `lists[].cards[].done` | No | boolean | — |
| `lists[].cards[].due` | No | string | YYYY-MM-DD or YYYY-MM-DDTHH:MM |
| `lists[].cards[].labels` | No | array of string | Label names (new names make new labels) or colours: green, yellow, orange, red, purple, blue, sky, lime, pink, gray |
| `lists[].cards[].members` | No | array of string | "me", or usernames or names of people who can open the board |
| `lists[].cards[].start` | No | string | YYYY-MM-DD |
| `lists[].cards[].title` | Yes | string | — |
| `lists[].title` | Yes | string | — |
| `title` | Yes | string | — |
| `workspace_id` | No | string | Defaults to the personal workspace |

</details>

## add_kanban_cards

**Add and assign tasks**

> Add a final proof to Review, assign it to me and set a January 14 deadline. Put a reader survey in Backlog.

```json
{
  "kanban_id": "KANBAN_ID",
  "cards": [
    {
      "title": "Final proof",
      "list": "Review",
      "members": [
        "me"
      ],
      "due": "2027-01-14",
      "labels": [
        "Editorial"
      ],
      "checklist": [
        "Check links",
        "Read on mobile"
      ]
    },
    {
      "title": "Reader survey",
      "list": "Backlog"
    }
  ]
}
```

A missing list name creates a list, so check spelling. Omitting `list` uses the first one. New label names also create labels. Assign only people who can open this board.

<details>
<summary>Input fields and accepted values</summary>

Required fields apply within their parent object. `[]` denotes each array item.

| Field | Required | Type or choices | Notes |
| --- | --- | --- | --- |
| `cards` | Yes | array of object | — |
| `cards[].checklist` | No | array of string | — |
| `cards[].description` | No | string | — |
| `cards[].done` | No | boolean | — |
| `cards[].due` | No | string | YYYY-MM-DD or YYYY-MM-DDTHH:MM |
| `cards[].labels` | No | array of string | Label names (new names make new labels) or colours: green, yellow, orange, red, purple, blue, sky, lime, pink, gray |
| `cards[].list` | No | string | List title or id; defaults to the first list |
| `cards[].members` | No | array of string | "me", or usernames or names of people who can open the board |
| `cards[].start` | No | string | YYYY-MM-DD |
| `cards[].title` | Yes | string | — |
| `kanban_id` | Yes | string | Kanban board id or its Hitet link |

</details>

## update_kanban_card

**Move a card and record completion**

> Move Final proof to the top of Published, check both review items and mark the card done.

```json
{
  "kanban_id": "KANBAN_ID",
  "card": "Final proof",
  "list": "Published",
  "position": "top",
  "check": [
    "Check links",
    "Read on mobile"
  ],
  "done": true
}
```

Moving and marking done are separate fields. Use `add_checklist` for new items and `check` for completed ones. Supplied `members` and `labels` replace the entire corresponding lists. Clear either with `[]`, or clear dates and description with an empty string. Use `archived` only when you intend to change archive status.

<details>
<summary>Input fields and accepted values</summary>

Required fields apply within their parent object. `[]` denotes each array item.

| Field | Required | Type or choices | Notes |
| --- | --- | --- | --- |
| `add_checklist` | No | array of string | — |
| `archived` | No | boolean | — |
| `card` | Yes | string | Card id or exact title |
| `check` | No | array of string | Checklist items (text or id) to tick |
| `description` | No | string | — |
| `done` | No | boolean | — |
| `due` | No | string | YYYY-MM-DD or YYYY-MM-DDTHH:MM, or empty to clear |
| `kanban_id` | Yes | string | Kanban board id or its Hitet link |
| `labels` | No | array of string | Replaces the labels |
| `list` | No | string | Move to this list (title or id) |
| `members` | No | array of string | Replaces the people on the card: "me", usernames or names |
| `position` | No | `top`, `bottom` | — |
| `start` | No | string | YYYY-MM-DD, or empty to clear |
| `title` | No | string | — |

</details>
