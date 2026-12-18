# Whiteboards and interactive HTML

[Overview](../README.md) · [Tool reference](tools.md) · [Object properties](../reference/types.md)

Use local keys inside one operations array and stored IDs in later calls. To send a shape behind other objects use order with how back. Inspect the preview for clipping. HTML prototypes run inline in a sandbox without networking, cookies, localStorage or pop-ups. Render the first screen in static HTML. Choose iphone, android, desktop or none. The HTML limit is 200,000 characters. Read with detail full for the source.

## Feature rollout flowchart

> Draw "Feature rollout flowchart" in Hitet. Start at "Enroll pilot" and ask "Activation improves?". Yes leads to "Expand cohort". No leads to "Interview drop-offs" and then back to the decision. Add this review reminder beside the flow: Pause if support tickets rise even when activation improves.

Follow both exits from "Activation improves?". Only "Interview drop-offs" should loop back. The reminder belongs beside the flow.

[Full recipe](https://github.com/Hitet/mcp-examples/blob/main/product/feature-rollout-flowchart.md)

[create_file](tools.md#create_file)

```json
{
  "kind": "board",
  "title": "Feature rollout flowchart",
  "operations": [
    {
      "op": "add",
      "type": "flowchart",
      "props": {
        "direction": "TB",
        "nodes": [
          {
            "id": "begin",
            "label": "Enroll pilot",
            "shape": "start"
          },
          {
            "id": "gate",
            "label": "Activation improves?",
            "shape": "decision"
          },
          {
            "id": "pass",
            "label": "Expand cohort",
            "shape": "end"
          },
          {
            "id": "retry",
            "label": "Interview drop-offs",
            "shape": "process"
          }
        ],
        "edges": [
          {
            "from": "begin",
            "to": "gate"
          },
          {
            "from": "gate",
            "to": "pass",
            "label": "Yes"
          },
          {
            "from": "gate",
            "to": "retry",
            "label": "No"
          },
          {
            "from": "retry",
            "to": "gate"
          }
        ]
      }
    }
  ]
}
```

[edit_file](tools.md#edit_file)

```json
{
  "id": "BOARD_ID",
  "operations": [
    {
      "op": "add",
      "type": "sticky",
      "props": {
        "text": "Pause if support tickets rise even when activation improves.",
        "tone": "yellow"
      }
    }
  ]
}
```

## Connect a new step to an existing diagram

> Read my order flow. After I confirm the existing dispatch object, connect it to a new Delivery receipt node with an arrow labeled Delivered.

Replace the source with the stored object ID from the read. The destination key is local to the addition. Verify the arrow direction.

[Full recipe](https://github.com/Hitet/mcp-examples/blob/main/canvas/connect-a-new-step-to-an-existing-diagram.md)

[get_file](tools.md#get_file)

```json
{
  "id": "BOARD_ID",
  "detail": "full"
}
```

[edit_file](tools.md#edit_file)

```json
{
  "id": "BOARD_ID",
  "operations": [
    {
      "op": "add",
      "type": "rounded",
      "props": {
        "text": "Delivery receipt"
      },
      "key": "receipt"
    },
    {
      "op": "add",
      "type": "connector",
      "props": {
        "from": "DISPATCH_OBJECT_ID",
        "to": "receipt",
        "text": "Delivered"
      }
    }
  ]
}
```

## Move a background behind a diagram

> Inspect the board and put the selected enclosure behind the diagram. Check for clipped labels.

Replace BACKGROUND_ID with the enclosure ID. Inspect the preview after the change. Intentional containment can appear as overlap.

[Full recipe](https://github.com/Hitet/mcp-examples/blob/main/editor/layers.md)

[get_file](tools.md#get_file)

```json
{
  "id": "BOARD_ID",
  "detail": "full"
}
```

[edit_file](tools.md#edit_file)

```json
{
  "id": "BOARD_ID",
  "operations": [
    {
      "op": "order",
      "how": "back",
      "id": "BACKGROUND_ID"
    }
  ]
}
```

[preview](tools.md#preview)

```json
{
  "id": "BOARD_ID",
  "max_size": 1400
}
```

## Interactive prototypes across devices

> Build a two-screen RSVP demo for iPhone, Android and desktop. Let me toggle my attendance and review the choice.

Start each prototype on the board. Toggle attendance, review and go back. The first screen must be visible before scripts run. State is local and resets on restart.

[Full recipe](https://github.com/Hitet/mcp-examples/blob/main/editor/prototype.md)

[discover](tools.md#discover)

```json
{
  "types": [
    "html"
  ]
}
```

[create_file](tools.md#create_file)

```json
{
  "kind": "board",
  "title": "RSVP prototype",
  "operations": [
    {
      "op": "add",
      "type": "html",
      "props": {
        "frame": "iphone",
        "text": "iphone",
        "x": 0,
        "y": 0,
        "html": "<!doctype html><meta name=\"viewport\" content=\"width=device-width,initial-scale=1\"><style>body{font:18px system-ui;padding:7%;color:#232745}button{display:block;margin-top:2rem;padding:1rem;background:#503ac5;color:white;border:0;border-radius:12px}</style><main><h1>Design meetup</h1><label><input id=\"yes\" type=\"checkbox\"> I will attend</label><button>Review</button></main><section hidden><h1>Your RSVP</h1><output></output><button>Back</button></section><script>const q=s=>document.querySelector(s);q('main button').onclick=()=>{q('output').textContent=q('#yes').checked?'Attending':'Declined';q('main').hidden=true;q('section').hidden=false};q('section button').onclick=()=>{q('section').hidden=true;q('main').hidden=false}</script>"
      }
    },
    {
      "op": "add",
      "type": "html",
      "props": {
        "frame": "android",
        "text": "android",
        "x": 500,
        "y": 0,
        "html": "<!doctype html><meta name=\"viewport\" content=\"width=device-width,initial-scale=1\"><style>body{font:18px system-ui;padding:7%;color:#232745}button{display:block;margin-top:2rem;padding:1rem;background:#503ac5;color:white;border:0;border-radius:12px}</style><main><h1>Design meetup</h1><label><input id=\"yes\" type=\"checkbox\"> I will attend</label><button>Review</button></main><section hidden><h1>Your RSVP</h1><output></output><button>Back</button></section><script>const q=s=>document.querySelector(s);q('main button').onclick=()=>{q('output').textContent=q('#yes').checked?'Attending':'Declined';q('main').hidden=true;q('section').hidden=false};q('section button').onclick=()=>{q('section').hidden=true;q('main').hidden=false}</script>"
      }
    },
    {
      "op": "add",
      "type": "html",
      "props": {
        "frame": "desktop",
        "text": "desktop",
        "x": 1000,
        "y": 0,
        "html": "<!doctype html><meta name=\"viewport\" content=\"width=device-width,initial-scale=1\"><style>body{font:18px system-ui;padding:7%;color:#232745}button{display:block;margin-top:2rem;padding:1rem;background:#503ac5;color:white;border:0;border-radius:12px}</style><main><h1>Design meetup</h1><label><input id=\"yes\" type=\"checkbox\"> I will attend</label><button>Review</button></main><section hidden><h1>Your RSVP</h1><output></output><button>Back</button></section><script>const q=s=>document.querySelector(s);q('main button').onclick=()=>{q('output').textContent=q('#yes').checked?'Attending':'Declined';q('main').hidden=true;q('section').hidden=false};q('section button').onclick=()=>{q('section').hidden=true;q('main').hidden=false}</script>"
      }
    }
  ]
}
```

[get_file](tools.md#get_file)

```json
{
  "id": "BOARD_ID",
  "detail": "full"
}
```
