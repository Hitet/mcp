# Hitet object reference

[Tool guide](../docs/tools.md#discover) · Catalogue `fdef84be4053` · 18 December 2026

Use qualified names in discovery (for example `form.text`). In operations use the local type name in the destination file. Some names occur in multiple contexts. Shared fields refer to earlier entries within each group below. For current defaults query the type individually.

### Discovery query

```json
{
  "types": [
    "sticky",
    "text",
    "table",
    "mindmap",
    "image"
  ]
}
```

```text
## sticky: Sticky note (on boards, group general, 240x240, gets higher with its text)
The text size fits itself to the note; set fontSize only to fix it.
- text: a text, at most 10000 characters. The text. \n starts a new line. In a checklist, done lines begin with "[x] ".
- tone: one of white, smoke, gray, slate, blue, indigo, purple, pink, mint, green, brown, crimson, red, orange, yellow. A colour of the palette. Sets fill, outline and text so they go together; prefer it to single colours. New: "purple".
- fill: #rrggbb or a palette name. Background. New: "#d1baf9".
- border: #rrggbb, transparent or a palette name. Outline colour (the line itself of lines and drawings). New: "#7c3aed".
- borderWidth: a number from 0 to 64. Width of the outline.
- borderStyle: one of solid, dashed, dotted, none. Style of the outline. New: "solid".
- color: #rrggbb, transparent or a palette name. Colour of the text (of a wireframe component: its one colour). New: "#263c46".
- iconColor: #rrggbb, transparent or a palette name. Colour of the icon on the object; without it the colour of the text.
- icon: the name of an icon. Name of an icon, such as ShoppingCart; find them with discover {"group":"icons","query":"cart"}.
- fontSize: a number from 4 to 256. Text size in pixels. XS 13, S 15, M 18, L 21, XL 27, XXL 36.
- fontWeight: one of 400, 500, 600, 700, 800. Weight of the text: 700 is bold.
- italic: true or false. Italic text.
- underline: true or false. Underlined text.
- strike: true or false. Text struck through.
- textCode: true or false. Monospace text.
- highlight: true or false. Text marked yellow.
- align: one of left, center, right. Where lines of text stand. New: "left".
- verticalAlign: one of top, middle, bottom. Where the text stands from top to bottom. New: "top".
- listStyle: one of none, bullet, number, check. Every line as an item of a list. In a checklist (check) done lines begin with "[x] ". New: "none".
- fontFamily: one of sans, serif, mono, roboto, montserrat, nunito, oswald, lora, playfair, slab, caveat. Font of the text. New: "sans".
- lineHeight: a number from 0.8 to 3. Distance of lines, as a multiple of the text size.
- padding: a number from 0 to 80. Room between the edge and the text.
- radius: a number from 0 to 1000. Radius of the corners. A rectangle with one becomes a rounded rectangle.
- opacity: a number from 0 to 1. 1 is opaque, 0 cannot be seen. New: 1.
- rotation: a number from 0 to just under 360. Turn in degrees, from 0 to 359.9. Shapes turned by 90, 180 or 270 keep their text upright. New: 0.
- url: an address that starts with http:// or https://. Link of the object.
- locked: true or false. A locked object cannot be changed until it is unlocked with locked: false.
- keepAspect: true or false. Keeps its proportions when a person resizes it.
- author: a text, at most 80 characters. Name of who wrote the note.
- showAuthor: true or false. The name of the author shows on the note.
- x: a number from -10000000 to 10000000. Left edge on the board, whatever the object is in.
- y: a number from -10000000 to 10000000. Top edge on the board.
- width: a number from 4 to 20000. Width.
- height: a number from 4 to 20000. Height. Objects that grow with their text may get higher.
Example: {"op":"add","type":"sticky","props":{"text":"Idea","tone":"yellow"}}

## text: Text (on boards, group general, 72x24, as large as its text)
As wide as its text. For a paragraph set width with fixedWidth: true.
- look: one of fill. How the colour is worn: fill (solid), outline (light fill with an outline), dash (dashed outline), transparent (no box).
- fixedWidth: true or false. The width stays and the text wraps in it; else the object is as wide as its text. Set with width.
- As described above: text, tone, color (new: "#263c46"), fontSize (new: 18), fontWeight, italic, underline, strike, textCode, highlight, align (new: "left"), listStyle (new: "none"), fontFamily (new: "sans"), lineHeight (new: 1.3333), padding, opacity (new: 1), rotation (new: 0), url, locked, x, y, width, height.
Example: {"op":"add","type":"text","props":{"text":"A title","fontSize":36,"fontWeight":"700"}}

## text: Title and description (in forms, group questions)
A heading and a text between questions, nothing to answer.
- title: a text, at most 300 characters. The question. New: "Untitled title".
- description: a text, at most 5000 characters. Help under the question.
- conditions: a list of at most 10, each an object {question, op (is | is_not | contains | not_contains | answered | empty | gt | lt), value?}. Shows this only when answers of earlier questions match. On a section it counts for the whole section.
- match: one of all, any. Whether all conditions must hold or any one. New: "all".
- type: one of short, long, choice, checkboxes, dropdown, scale, rating, grid, date, time, number, email, phone, url, file, hidden, section, text. Another type of question; what fits it is kept.
Example: {"op":"add","type":"text","props":{"title":"Thank you","description":"Two more questions."}}

## table: Table (on boards, group general, 192x80, gets higher with its text)
For single cells, rows and columns of a table that exists use setCells, insertRows, deleteRows, moveRow and the same for columns.
- cells: a list of 1 to 20 rows, each a list of 1 to 12 texts of at most 500 characters. All texts of the table: a list of rows, each a list of cells, all rows equally long. New: [["",""],["",""]].
- fills: a list of at most 20, each a list of at most 12, each "", #rrggbb or a palette name. Background of the cells, shaped like cells. A palette name gives its light tint, #rrggbb that very colour.
- widths: a list of at most 12, each a whole number from 0 to 2000. Width of each column; the table gets as wide as they are together. null makes them equally wide.
- tableHeader: true or false. The first row is a header. New: true.
- tableStripes: true or false. Every other row is tinted.
- tableLook: one of contrast, filled. contrast: the header is filled with the colour; filled: the whole table is tinted.
- setCells: a list of 1 to 240, each an object {row, column, text}. Change some cells and leave the others.
- insertRows: an object {at, count?}. Put empty rows before row "at".
- deleteRows: an object {at, count?}. Delete rows from "at" on.
- moveRow: an object {from, to}. Move one row to another position.
- insertColumns: an object {at, count?}. Put empty columns before column "at".
- deleteColumns: an object {at, count?}. Delete columns from "at" on.
- moveColumn: an object {from, to}. Move one column to another position.
- As described above: tone, border (new: "#c2c5ca"), borderWidth, borderStyle (new: "solid"), color (new: "#263c46"), fontSize (new: 18), fontWeight, italic, underline, strike, textCode, highlight, align, verticalAlign, fontFamily (new: "sans"), lineHeight (new: 1.333), padding, radius, opacity (new: 1), url, locked, keepAspect, x, y, width, height.
Example: {"op":"add","type":"table","props":{"cells":[["Name","Price"],["Tea","3"]],"tableHeader":true}}

## table: Table (in docs, group blocks)
For single cells, rows and columns of a table that exists use setCells, insertRows, deleteRows, moveRow and the same for columns.
- rows: a list of 1 to 100 rows, each a list of 1 to 12 texts of at most 2000 characters. All texts of the table: a list of rows, each a list of cells, all rows equally long. Inline Markdown works. New: [["","",""],["","",""],["","",""]].
- header: true or false. The first row is a header. New: true.
- headerCol: true or false. The first column is a header.
- fills: a list of at most 100, each a list of at most 12, each "", #rrggbb or one of gray, red, orange, yellow, green, blue, purple, pink. Background of the cells, shaped like rows.
- widths: a list of at most 12, each a whole number from 0 to 2000. Width of each column.
- setCells: a list of 1 to 1200, each an object {row, column, text}. Change some cells and leave the others.
- indent: a whole number from 0 to 6. How far it is moved in: more indented blocks below belong to it. New: 0.
- As described above: insertRows, deleteRows, moveRow, insertColumns, deleteColumns, moveColumn.
Example: {"op":"add","type":"table","props":{"rows":[["Name","Price"],["Tea","3"]],"header":true}}

## mindmap: Mind map (on boards, group general, 161x72, as large as its text)
The central topic of a map on this board. A branch is another mindmap object added with parent: <id of a topic>.
Places of the branches are worked out by themselves. A whole map at once: type "outline".
- fill: #rrggbb, transparent or a palette name. Background. New: "#edf0f3".
- mindLayout: one of horizontal, vertical. Central topic only: the way the map grows. New: "horizontal".
- mindLines: one of curvy, angular. Central topic only: the lines of the map. New: "curvy".
- collapsed: true or false. The branch under this topic is folded.
- As described above: text (new: "Mind map"), tone, border (new: "#77949b"), borderWidth (new: 0), borderStyle (new: "solid"), color (new: "#263c46"), fontSize, fontWeight, italic, underline, strike, textCode, highlight, align, listStyle (new: "none"), fontFamily (new: "sans"), lineHeight, padding, opacity (new: 1), url, locked, fixedWidth, x, y, width, height.
Example: {"op":"add","type":"mindmap","props":{"text":"Launch"}}

## image: Image (on boards, group general, 192x96)
Get the media_id from add_image first. Give width or height alone to keep its proportions.
- flipX: true or false. Mirrored left to right (the text is not).
- flipY: true or false. Mirrored top to bottom (the text is not).
- mediaId: a media_id from add_image. The uploaded picture: a media_id from add_image.
- src: read only, a text. Address of a photo service's picture.
- credit: read only, an object. Who made the photo service's picture.
- imageFit: one of contain, cover, fill. How the picture fills its box: contain shows all of it, cover fills the box and cuts, fill stretches. New: "contain".
- As described above: text, radius, opacity (new: 1), rotation (new: 0), locked, keepAspect, x, y, width, height.

## image: Image (in docs, group blocks)
Get the media_id from add_image first, then add this block with it.
Its text is the alternative text.
- text: a text, at most 20000 characters. Alternative text of the picture.
- width: a whole number from 10 to 100. Width of the picture in per cent of the page; without it its own size.
- align: one of left, center, right. Where a picture narrower than the page stands. New: "center".
- As described above: mediaId, indent (new: 0).
```

### Discovery query

```json
{
  "types": [
    "file",
    "video",
    "icon",
    "link",
    "freehand"
  ]
}
```

```text
## file: File attachment (on boards, group general, 240x120)
Cannot be added by you. Files are attached by people in the app.
- text: a text, at most 10000 characters. The text. \n starts a new line. In a checklist, done lines begin with "[x] ".
- radius: a number from 0 to 1000. Radius of the corners. A rectangle with one becomes a rounded rectangle.
- opacity: a number from 0 to 1. 1 is opaque, 0 cannot be seen. New: 1.
- rotation: a number from 0 to just under 360. Turn in degrees, from 0 to 359.9. Shapes turned by 90, 180 or 270 keep their text upright. New: 0.
- locked: true or false. A locked object cannot be changed until it is unlocked with locked: false.
- keepAspect: true or false. Keeps its proportions when a person resizes it.
- x: a number from -10000000 to 10000000. Left edge on the board, whatever the object is in.
- y: a number from -10000000 to 10000000. Top edge on the board.
- width: a number from 4 to 20000. Width.
- height: a number from 4 to 20000. Height. Objects that grow with their text may get higher.

## file: File (in docs, group blocks)
Cannot be added by you. Files are attached by people in the app.
- mediaId: a media_id from add_image. The uploaded picture: a media_id from add_image.
- name: read only, a text, at most 190 characters. Name of the file.
- size: read only, a whole number from 0 to 100000000. Size of the file in bytes.
- indent: a whole number from 0 to 6. How far it is moved in: more indented blocks below belong to it. New: 0.

## file: File upload (in forms, group questions)
- title: a text, at most 300 characters. The question. New: "Untitled question".
- description: a text, at most 5000 characters. Help under the question.
- required: true or false. It must be answered.
- accept: a list of at most 5, each one of image, pdf, document, spreadsheet, presentation. Kinds of files taken; none named means all.
- maxFiles: a whole number from 1 to 10. Most files. New: 1.
- maxSize: a whole number from 1 to 10. Most MB a file. New: 10.
- conditions: a list of at most 10, each an object {question, op (is | is_not | contains | not_contains | answered | empty | gt | lt), value?}. Shows this only when answers of earlier questions match. On a section it counts for the whole section.
- match: one of all, any. Whether all conditions must hold or any one. New: "all".
- type: one of short, long, choice, checkboxes, dropdown, scale, rating, grid, date, time, number, email, phone, url, file, hidden, section, text. Another type of question; what fits it is kept.
Example: {"op":"add","type":"file","props":{"title":"Your CV","accept":["pdf"]}}

## video: Video (on boards, group general, 320x180)
Cannot be added by you. Uploaded videos are added by people in the app. For a video on the web add an embed with its address.
- videoLoop: true or false. Plays again and again.
- videoMuted: true or false. Plays without sound.
- As described above: text, radius, opacity (new: 1), rotation (new: 0), locked, keepAspect, x, y, width, height.

## icon: Icon (on boards, group general, 96x96)
- tone: one of white, smoke, gray, slate, blue, indigo, purple, pink, mint, green, brown, crimson, red, orange, yellow. A colour of the palette. Sets fill, outline and text so they go together; prefer it to single colours.
- look: one of fill. How the colour is worn: fill (solid), outline (light fill with an outline), dash (dashed outline), transparent (no box).
- borderWidth: a number from 0 to 64. Width of the outline.
- borderStyle: one of solid, dashed, dotted, none. Style of the outline. New: "solid".
- color: #rrggbb, transparent or a palette name. Colour of the text (of a wireframe component: its one colour). New: "#263c46".
- icon: the name of an icon. Name of an icon, such as ShoppingCart; find them with discover {"group":"icons","query":"cart"}. New: "sparkles".
- fontSize: a number from 4 to 256. Text size in pixels. XS 13, S 15, M 18, L 21, XL 27, XXL 36. New: 18.
- fontWeight: one of 400, 500, 600, 700, 800. Weight of the text: 700 is bold.
- italic: true or false. Italic text.
- underline: true or false. Underlined text.
- strike: true or false. Text struck through.
- textCode: true or false. Monospace text.
- highlight: true or false. Text marked yellow.
- align: one of left, center, right. Where lines of text stand.
- fontFamily: one of sans, serif, mono, roboto, montserrat, nunito, oswald, lora, playfair, slab, caveat. Font of the text. New: "sans".
- lineHeight: a number from 0.8 to 3. Distance of lines, as a multiple of the text size. New: 1.3333.
- url: an address that starts with http:// or https://. Link of the object.
- As described above: text, opacity (new: 1), rotation (new: 0), locked, keepAspect, x, y, width, height.
Example: {"op":"add","type":"icon","props":{"icon":"ShoppingCart","tone":"blue"}}

## link: Link (on boards, group general, 160x32, as large as its text)
Without a text it shows the host of its address.
- As described above: text, tone, color (new: "#263c46"), fontSize (new: 18), fontWeight, italic, underline, strike, textCode, highlight, fontFamily (new: "sans"), lineHeight (new: 1.3333), opacity (new: 1), rotation (new: 0), url, locked, x, y.
Example: {"op":"add","type":"link","props":{"url":"https://example.com/plan","text":"The plan"}}

## freehand: Freehand drawing (on boards, group general, 192x96)
- border: #rrggbb, transparent or a palette name. Outline colour (the line itself of lines and drawings). New: "#77949b".
- flipX: true or false. Mirrored left to right (the text is not).
- flipY: true or false. Mirrored top to bottom (the text is not).
- points: a list of 1 to 2000, each a list of 2, each a number from 0 to 1. The line as [x, y] points, each from 0 to 1 of the object's box.
- breaks: a list of at most 500, each a whole number from 1 to 1999. A drawing of several lines: the index in points where each further line begins, rising.
- brush: one of pen, marker, pencil, highlighter, spray. The pen it is drawn with. New: "pen".
- taper: true or false. A marker line that narrows where it was drawn fast.
- As described above: tone, borderWidth (new: 3), opacity (new: 1), rotation (new: 0), locked, keepAspect, x, y, width, height.
Example: {"op":"add","type":"freehand","props":{"points":[[0,0.5],[0.5,0],[1,0.5]],"width":200,"height":80}}
```

### Discovery query

```json
{
  "types": [
    "frame",
    "embed",
    "html",
    "group",
    "rectangle"
  ]
}
```

```text
## frame: Section (on boards, group general, 1344x756, holds other objects)
A section: give its id or key as parent to put objects in it. It grows with them.
Presenting a board shows its sections as slides.
- text: a text, at most 10000 characters. The text. \n starts a new line. In a checklist, done lines begin with "[x] ".
- tone: one of white, smoke, gray, slate, blue, indigo, purple, pink, mint, green, brown, crimson, red, orange, yellow. A colour of the palette. Sets fill, outline and text so they go together; prefer it to single colours.
- fill: #rrggbb, transparent or a palette name. Background. New: "transparent".
- border: #rrggbb, transparent or a palette name. Outline colour (the line itself of lines and drawings). New: "#c2c5ca".
- borderWidth: a number from 0 to 64. Width of the outline.
- color: #rrggbb, transparent or a palette name. Colour of the text (of a wireframe component: its one colour). New: "#263c46".
- fontSize: a number from 4 to 256. Text size in pixels. XS 13, S 15, M 18, L 21, XL 27, XXL 36.
- fontWeight: one of 400, 500, 600, 700, 800. Weight of the text: 700 is bold.
- italic: true or false. Italic text.
- underline: true or false. Underlined text.
- strike: true or false. Text struck through.
- textCode: true or false. Monospace text.
- highlight: true or false. Text marked yellow.
- align: one of left, center, right. Where lines of text stand.
- fontFamily: one of sans, serif, mono, roboto, montserrat, nunito, oswald, lora, playfair, slab, caveat. Font of the text. New: "sans".
- lineHeight: a number from 0.8 to 3. Distance of lines, as a multiple of the text size.
- radius: a number from 0 to 1000. Radius of the corners. A rectangle with one becomes a rounded rectangle.
- opacity: a number from 0 to 1. 1 is opaque, 0 cannot be seen. New: 1.
- url: an address that starts with http:// or https://. Link of the object.
- locked: true or false. A locked object cannot be changed until it is unlocked with locked: false.
- keepAspect: true or false. Keeps its proportions when a person resizes it.
- clip: true or false. What reaches over the edge is cut off.
- x: a number from -10000000 to 10000000. Left edge on the board, whatever the object is in.
- y: a number from -10000000 to 10000000. Top edge on the board.
- width: a number from 4 to 20000. Width.
- height: a number from 4 to 20000. Height. Objects that grow with their text may get higher.
Example: {"op":"add","type":"frame","props":{"text":"Plan"}}

## embed: Embed (on boards, group general, 480x304)
Shows a page of a known service (YouTube, Vimeo, Loom, Figma, Google Docs and others) on the board. Other addresses show as a link.
- rotation: a number from 0 to just under 360. Turn in degrees, from 0 to 359.9. Shapes turned by 90, 180 or 270 keep their text upright. New: 0.
- As described above: text, radius, opacity (new: 1), url, locked, keepAspect, x, y, width, height.
Example: {"op":"add","type":"embed","props":{"url":"https://www.youtube.com/watch?v=aqz-KE-bpKQ"}}

## embed: Embed (in docs, group blocks)
Shows a video or a page of a known service (YouTube, Vimeo, Loom, Figma, Google Docs and others); other addresses show as a link.
- url: an address that starts with https://. Address, starting with https://.
- indent: a whole number from 0 to 6. How far it is moved in: more indented blocks below belong to it. New: 0.
Example: {"op":"add","type":"embed","props":{"url":"https://www.youtube.com/watch?v=aqz-KE-bpKQ"}}

## html: HTML prototype (on boards, group general, 432x892)
An interactive prototype: one whole HTML document (HTML, CSS and JavaScript) shown in a device frame (frame: iphone, android, desktop) or bare (none). The text is its name, shown above it.
The board shows a still picture of the page without its scripts, so write the first screen in HTML. People start it with ▶ or a click; it then runs as a page in the frame.
It runs in a sandbox: no network (fetch, WebSocket, scripts, styles, fonts and pictures from other addresses are blocked), no cookies or localStorage, no pop-ups, alert or confirm, nothing of Hitet or the person. Put everything inline: <style>, <script>, pictures as data: addresses. Keep its state in variables.
Without width and height it gets the size of its frame (behaviour.sizes); changing frame resizes it the same way. The page fills the screen of the frame: in a phone about 404 pixels wide, under the status bar.
Only agents create and change it (edit_file); get_file with detail "full" gives its html back. Changing html restarts it for people who run it.
- html: a text, not empty, at most 200000 characters. The whole HTML document of the prototype, with its CSS in <style> and its JavaScript in <script>. Runs in a sandbox: no network, no cookies, nothing of Hitet.
- frame: one of iphone, android, desktop, none. The device the prototype is shown in; none shows the page bare. New: "iphone".
- As described above: text, opacity (new: 1), locked, keepAspect, x, y, width, height.
Example: {"op":"add","type":"html","props":{"text":"Sign in","frame":"iphone","html":"<!doctype html><html><head><meta name=\"viewport\" content=\"width=device-width\"><style>body{margin:0;font:16px system-ui;display:grid;place-items:center;height:100vh}button{padding:12px 20px;border:0;border-radius:10px;background:#2563eb;color:#fff;font:inherit}</style></head><body><button id=\"b\">Tap me</button><script>let n=0;b.onclick=()=>b.textContent=\"Tapped \"+(++n);</script></body></html>"}}

## group: Group (on boards, group general, 192x96, holds other objects, takes no connectors)
Cannot be added by you. Made from objects that exist: {"op":"group","ids":[...]}.
- As described above: locked, x, y.

## rectangle: Rectangle (on boards, group shapes, 192x96, gets higher with its text)
- look: one of fill, outline, dash, transparent. How the colour is worn: fill (solid), outline (light fill with an outline), dash (dashed outline), transparent (no box). New: "outline".
- borderStyle: one of solid, dashed, dotted, none. Style of the outline. New: "solid".
- iconColor: #rrggbb, transparent or a palette name. Colour of the icon on the object; without it the colour of the text.
- icon: the name of an icon. Name of an icon, such as ShoppingCart; find them with discover {"group":"icons","query":"cart"}.
- verticalAlign: one of top, middle, bottom. Where the text stands from top to bottom.
- listStyle: one of none, bullet, number, check. Every line as an item of a list. In a checklist (check) done lines begin with "[x] ". New: "none".
- padding: a number from 0 to 80. Room between the edge and the text.
- flipX: true or false. Mirrored left to right (the text is not).
- flipY: true or false. Mirrored top to bottom (the text is not).
- As described above: text, tone (new: "slate"), fill (new: "#e1e4e5"), border (new: "#263c46"), borderWidth (new: 2), color (new: "#1a2233"), fontSize (new: 18), fontWeight, italic, underline, strike, textCode, highlight, align, fontFamily (new: "sans"), lineHeight (new: 1.3333), radius, opacity (new: 1), rotation (new: 0), url, locked, keepAspect, x, y, width, height.
Example: {"op":"add","type":"rectangle","props":{"text":"Rectangle"}}
```

### Discovery query

```json
{
  "types": [
    "rounded",
    "pill",
    "ellipse",
    "circle",
    "diamond"
  ]
}
```

```text
## rounded: Rounded rectangle (on boards, group shapes, 192x96, gets higher with its text)
- text: a text, at most 10000 characters. The text. \n starts a new line. In a checklist, done lines begin with "[x] ".
- tone: one of white, smoke, gray, slate, blue, indigo, purple, pink, mint, green, brown, crimson, red, orange, yellow. A colour of the palette. Sets fill, outline and text so they go together; prefer it to single colours. New: "slate".
- look: one of fill, outline, dash, transparent. How the colour is worn: fill (solid), outline (light fill with an outline), dash (dashed outline), transparent (no box). New: "outline".
- fill: #rrggbb, transparent or a palette name. Background. New: "#e1e4e5".
- border: #rrggbb, transparent or a palette name. Outline colour (the line itself of lines and drawings). New: "#263c46".
- borderWidth: a number from 0 to 64. Width of the outline. New: 2.
- borderStyle: one of solid, dashed, dotted, none. Style of the outline. New: "solid".
- color: #rrggbb, transparent or a palette name. Colour of the text (of a wireframe component: its one colour). New: "#1a2233".
- iconColor: #rrggbb, transparent or a palette name. Colour of the icon on the object; without it the colour of the text.
- icon: the name of an icon. Name of an icon, such as ShoppingCart; find them with discover {"group":"icons","query":"cart"}.
- fontSize: a number from 4 to 256. Text size in pixels. XS 13, S 15, M 18, L 21, XL 27, XXL 36. New: 18.
- fontWeight: one of 400, 500, 600, 700, 800. Weight of the text: 700 is bold.
- italic: true or false. Italic text.
- underline: true or false. Underlined text.
- strike: true or false. Text struck through.
- textCode: true or false. Monospace text.
- highlight: true or false. Text marked yellow.
- align: one of left, center, right. Where lines of text stand.
- verticalAlign: one of top, middle, bottom. Where the text stands from top to bottom.
- listStyle: one of none, bullet, number, check. Every line as an item of a list. In a checklist (check) done lines begin with "[x] ". New: "none".
- fontFamily: one of sans, serif, mono, roboto, montserrat, nunito, oswald, lora, playfair, slab, caveat. Font of the text. New: "sans".
- lineHeight: a number from 0.8 to 3. Distance of lines, as a multiple of the text size. New: 1.3333.
- padding: a number from 0 to 80. Room between the edge and the text.
- radius: a number from 0 to 1000. Radius of the corners. A rectangle with one becomes a rounded rectangle.
- opacity: a number from 0 to 1. 1 is opaque, 0 cannot be seen. New: 1.
- rotation: a number from 0 to just under 360. Turn in degrees, from 0 to 359.9. Shapes turned by 90, 180 or 270 keep their text upright. New: 0.
- flipX: true or false. Mirrored left to right (the text is not).
- flipY: true or false. Mirrored top to bottom (the text is not).
- url: an address that starts with http:// or https://. Link of the object.
- locked: true or false. A locked object cannot be changed until it is unlocked with locked: false.
- keepAspect: true or false. Keeps its proportions when a person resizes it.
- x: a number from -10000000 to 10000000. Left edge on the board, whatever the object is in.
- y: a number from -10000000 to 10000000. Top edge on the board.
- width: a number from 4 to 20000. Width.
- height: a number from 4 to 20000. Height. Objects that grow with their text may get higher.
Example: {"op":"add","type":"rounded","props":{"text":"Rounded rectangle"}}

## pill: Pill (on boards, group shapes, 192x96, gets higher with its text)
- As described above: text, tone (new: "slate"), look (new: "outline"), fill (new: "#e1e4e5"), border (new: "#263c46"), borderWidth (new: 2), borderStyle (new: "solid"), color (new: "#1a2233"), iconColor, icon, fontSize (new: 18), fontWeight, italic, underline, strike, textCode, highlight, align, verticalAlign, listStyle (new: "none"), fontFamily (new: "sans"), lineHeight (new: 1.3333), padding, opacity (new: 1), rotation (new: 0), flipX, flipY, url, locked, keepAspect, x, y, width, height.
Example: {"op":"add","type":"pill","props":{"text":"Pill"}}

## ellipse: Oval (on boards, group shapes, 144x144, gets higher with its text)
Once added it reads as "circle".
- As described above: text, tone (new: "slate"), look (new: "outline"), fill (new: "#e1e4e5"), border (new: "#263c46"), borderWidth (new: 2), borderStyle (new: "solid"), color (new: "#1a2233"), iconColor, icon, fontSize (new: 18), fontWeight, italic, underline, strike, textCode, highlight, align, verticalAlign, listStyle (new: "none"), fontFamily (new: "sans"), lineHeight (new: 1.3333), padding, opacity (new: 1), rotation (new: 0), flipX, flipY, url, locked, keepAspect, x, y, width, height.
Example: {"op":"add","type":"ellipse","props":{"text":"Oval"}}

## circle: Circle (on boards, group shapes, 144x144, gets higher with its text)
- As described above: text, tone (new: "slate"), look (new: "outline"), fill (new: "#e1e4e5"), border (new: "#263c46"), borderWidth (new: 2), borderStyle (new: "solid"), color (new: "#1a2233"), iconColor, icon, fontSize (new: 18), fontWeight, italic, underline, strike, textCode, highlight, align, verticalAlign, listStyle (new: "none"), fontFamily (new: "sans"), lineHeight (new: 1.3333), padding, opacity (new: 1), rotation (new: 0), flipX, flipY, url, locked, keepAspect, x, y, width, height.
Example: {"op":"add","type":"circle","props":{"text":"Circle"}}

## diamond: Diamond (on boards, group shapes, 192x144, gets higher with its text)
- As described above: text, tone (new: "slate"), look (new: "outline"), fill (new: "#e1e4e5"), border (new: "#263c46"), borderWidth (new: 2), borderStyle (new: "solid"), color (new: "#1a2233"), iconColor, icon, fontSize (new: 18), fontWeight, italic, underline, strike, textCode, highlight, align, verticalAlign, listStyle (new: "none"), fontFamily (new: "sans"), lineHeight (new: 1.3333), padding, opacity (new: 1), rotation (new: 0), flipX, flipY, url, locked, keepAspect, x, y, width, height.
Example: {"op":"add","type":"diamond","props":{"text":"Diamond"}}
```

### Discovery query

```json
{
  "types": [
    "parallelogram",
    "flipped-parallelogram",
    "trapezoid",
    "triangle",
    "hexagon"
  ]
}
```

```text
## parallelogram: Parallelogram (on boards, group shapes, 240x96, gets higher with its text)
- text: a text, at most 10000 characters. The text. \n starts a new line. In a checklist, done lines begin with "[x] ".
- tone: one of white, smoke, gray, slate, blue, indigo, purple, pink, mint, green, brown, crimson, red, orange, yellow. A colour of the palette. Sets fill, outline and text so they go together; prefer it to single colours. New: "slate".
- look: one of fill, outline, dash, transparent. How the colour is worn: fill (solid), outline (light fill with an outline), dash (dashed outline), transparent (no box). New: "outline".
- fill: #rrggbb, transparent or a palette name. Background. New: "#e1e4e5".
- border: #rrggbb, transparent or a palette name. Outline colour (the line itself of lines and drawings). New: "#263c46".
- borderWidth: a number from 0 to 64. Width of the outline. New: 2.
- borderStyle: one of solid, dashed, dotted, none. Style of the outline. New: "solid".
- color: #rrggbb, transparent or a palette name. Colour of the text (of a wireframe component: its one colour). New: "#1a2233".
- iconColor: #rrggbb, transparent or a palette name. Colour of the icon on the object; without it the colour of the text.
- icon: the name of an icon. Name of an icon, such as ShoppingCart; find them with discover {"group":"icons","query":"cart"}.
- fontSize: a number from 4 to 256. Text size in pixels. XS 13, S 15, M 18, L 21, XL 27, XXL 36. New: 18.
- fontWeight: one of 400, 500, 600, 700, 800. Weight of the text: 700 is bold.
- italic: true or false. Italic text.
- underline: true or false. Underlined text.
- strike: true or false. Text struck through.
- textCode: true or false. Monospace text.
- highlight: true or false. Text marked yellow.
- align: one of left, center, right. Where lines of text stand.
- verticalAlign: one of top, middle, bottom. Where the text stands from top to bottom.
- listStyle: one of none, bullet, number, check. Every line as an item of a list. In a checklist (check) done lines begin with "[x] ". New: "none".
- fontFamily: one of sans, serif, mono, roboto, montserrat, nunito, oswald, lora, playfair, slab, caveat. Font of the text. New: "sans".
- lineHeight: a number from 0.8 to 3. Distance of lines, as a multiple of the text size. New: 1.3333.
- padding: a number from 0 to 80. Room between the edge and the text.
- opacity: a number from 0 to 1. 1 is opaque, 0 cannot be seen. New: 1.
- rotation: a number from 0 to just under 360. Turn in degrees, from 0 to 359.9. Shapes turned by 90, 180 or 270 keep their text upright. New: 0.
- flipX: true or false. Mirrored left to right (the text is not).
- flipY: true or false. Mirrored top to bottom (the text is not).
- url: an address that starts with http:// or https://. Link of the object.
- locked: true or false. A locked object cannot be changed until it is unlocked with locked: false.
- keepAspect: true or false. Keeps its proportions when a person resizes it.
- x: a number from -10000000 to 10000000. Left edge on the board, whatever the object is in.
- y: a number from -10000000 to 10000000. Top edge on the board.
- width: a number from 4 to 20000. Width.
- height: a number from 4 to 20000. Height. Objects that grow with their text may get higher.
Example: {"op":"add","type":"parallelogram","props":{"text":"Parallelogram"}}

## flipped-parallelogram: Flipped parallelogram (on boards, group shapes, 240x96, gets higher with its text)
- As described above: text, tone (new: "slate"), look (new: "outline"), fill (new: "#e1e4e5"), border (new: "#263c46"), borderWidth (new: 2), borderStyle (new: "solid"), color (new: "#1a2233"), iconColor, icon, fontSize (new: 18), fontWeight, italic, underline, strike, textCode, highlight, align, verticalAlign, listStyle (new: "none"), fontFamily (new: "sans"), lineHeight (new: 1.3333), padding, opacity (new: 1), rotation (new: 0), flipX, flipY, url, locked, keepAspect, x, y, width, height.
Example: {"op":"add","type":"flipped-parallelogram","props":{"text":"Flipped parallelogram"}}

## trapezoid: Trapezoid (on boards, group shapes, 240x96, gets higher with its text)
- As described above: text, tone (new: "slate"), look (new: "outline"), fill (new: "#e1e4e5"), border (new: "#263c46"), borderWidth (new: 2), borderStyle (new: "solid"), color (new: "#1a2233"), iconColor, icon, fontSize (new: 18), fontWeight, italic, underline, strike, textCode, highlight, align, verticalAlign, listStyle (new: "none"), fontFamily (new: "sans"), lineHeight (new: 1.3333), padding, opacity (new: 1), rotation (new: 0), flipX, flipY, url, locked, keepAspect, x, y, width, height.
Example: {"op":"add","type":"trapezoid","props":{"text":"Trapezoid"}}

## triangle: Triangle (on boards, group shapes, 192x144, gets higher with its text)
- As described above: text, tone (new: "slate"), look (new: "outline"), fill (new: "#e1e4e5"), border (new: "#263c46"), borderWidth (new: 2), borderStyle (new: "solid"), color (new: "#1a2233"), iconColor, icon, fontSize (new: 18), fontWeight, italic, underline, strike, textCode, highlight, align, verticalAlign, listStyle (new: "none"), fontFamily (new: "sans"), lineHeight (new: 1.3333), padding, opacity (new: 1), rotation (new: 0), flipX, flipY, url, locked, keepAspect, x, y, width, height.
Example: {"op":"add","type":"triangle","props":{"text":"Triangle"}}

## hexagon: Hexagon (on boards, group shapes, 192x168, gets higher with its text)
- As described above: text, tone (new: "slate"), look (new: "outline"), fill (new: "#e1e4e5"), border (new: "#263c46"), borderWidth (new: 2), borderStyle (new: "solid"), color (new: "#1a2233"), iconColor, icon, fontSize (new: 18), fontWeight, italic, underline, strike, textCode, highlight, align, verticalAlign, listStyle (new: "none"), fontFamily (new: "sans"), lineHeight (new: 1.3333), padding, opacity (new: 1), rotation (new: 0), flipX, flipY, url, locked, keepAspect, x, y, width, height.
Example: {"op":"add","type":"hexagon","props":{"text":"Hexagon"}}
```

### Discovery query

```json
{
  "types": [
    "cylinder",
    "actor",
    "sequence",
    "code",
    "annotation"
  ]
}
```

```text
## cylinder: Cylinder (on boards, group shapes, 192x120, gets higher with its text)
- text: a text, at most 10000 characters. The text. \n starts a new line. In a checklist, done lines begin with "[x] ".
- tone: one of white, smoke, gray, slate, blue, indigo, purple, pink, mint, green, brown, crimson, red, orange, yellow. A colour of the palette. Sets fill, outline and text so they go together; prefer it to single colours. New: "slate".
- look: one of fill, outline, dash, transparent. How the colour is worn: fill (solid), outline (light fill with an outline), dash (dashed outline), transparent (no box). New: "outline".
- fill: #rrggbb, transparent or a palette name. Background. New: "#e1e4e5".
- border: #rrggbb, transparent or a palette name. Outline colour (the line itself of lines and drawings). New: "#263c46".
- borderWidth: a number from 0 to 64. Width of the outline. New: 2.
- borderStyle: one of solid, dashed, dotted, none. Style of the outline. New: "solid".
- color: #rrggbb, transparent or a palette name. Colour of the text (of a wireframe component: its one colour). New: "#1a2233".
- iconColor: #rrggbb, transparent or a palette name. Colour of the icon on the object; without it the colour of the text.
- icon: the name of an icon. Name of an icon, such as ShoppingCart; find them with discover {"group":"icons","query":"cart"}.
- fontSize: a number from 4 to 256. Text size in pixels. XS 13, S 15, M 18, L 21, XL 27, XXL 36. New: 18.
- fontWeight: one of 400, 500, 600, 700, 800. Weight of the text: 700 is bold.
- italic: true or false. Italic text.
- underline: true or false. Underlined text.
- strike: true or false. Text struck through.
- textCode: true or false. Monospace text.
- highlight: true or false. Text marked yellow.
- align: one of left, center, right. Where lines of text stand.
- verticalAlign: one of top, middle, bottom. Where the text stands from top to bottom.
- listStyle: one of none, bullet, number, check. Every line as an item of a list. In a checklist (check) done lines begin with "[x] ". New: "none".
- fontFamily: one of sans, serif, mono, roboto, montserrat, nunito, oswald, lora, playfair, slab, caveat. Font of the text. New: "sans".
- lineHeight: a number from 0.8 to 3. Distance of lines, as a multiple of the text size. New: 1.3333.
- padding: a number from 0 to 80. Room between the edge and the text.
- opacity: a number from 0 to 1. 1 is opaque, 0 cannot be seen. New: 1.
- rotation: a number from 0 to just under 360. Turn in degrees, from 0 to 359.9. Shapes turned by 90, 180 or 270 keep their text upright. New: 0.
- flipX: true or false. Mirrored left to right (the text is not).
- flipY: true or false. Mirrored top to bottom (the text is not).
- url: an address that starts with http:// or https://. Link of the object.
- locked: true or false. A locked object cannot be changed until it is unlocked with locked: false.
- keepAspect: true or false. Keeps its proportions when a person resizes it.
- x: a number from -10000000 to 10000000. Left edge on the board, whatever the object is in.
- y: a number from -10000000 to 10000000. Top edge on the board.
- width: a number from 4 to 20000. Width.
- height: a number from 4 to 20000. Height. Objects that grow with their text may get higher.
Example: {"op":"add","type":"cylinder","props":{"text":"Cylinder"}}

## actor: Sequence diagram actor (on boards, group shapes, 192x384, gets higher with its text)
- As described above: text, tone, look (new: "outline"), fill (new: "#f0e2fc"), border (new: "#9333ea"), borderWidth (new: 2), borderStyle (new: "solid"), color (new: "#1a2233"), iconColor, icon, fontSize (new: 18), fontWeight, italic, underline, strike, textCode, highlight, align, verticalAlign, listStyle (new: "none"), fontFamily (new: "sans"), lineHeight (new: 1.3333), padding, opacity (new: 1), rotation (new: 0), url, locked, keepAspect, x, y, width, height.
Example: {"op":"add","type":"actor","props":{"text":"Sequence diagram actor"}}

## sequence: Sequence diagram (on boards, group shapes, 404x266, as large as its text)
The text is the source of the diagram: one message a line, "Ann -> Bob: Hello", "Bob --> Ann: Hi" for an answer.
- As described above: text (new: "User -> App: Opens the board\nApp -> Server: Load the board\nS…"), tone, look, fill (new: "#ffffff"), border (new: "#77949b"), borderWidth, borderStyle (new: "solid"), color (new: "#263c46"), opacity (new: 1), rotation (new: 0), url, locked, keepAspect, x, y, width, height.
Example: {"op":"add","type":"sequence","props":{"text":"Ann -> Bob: Hello\nBob --> Ann: Hi"}}

## code: Code (on boards, group shapes, 780x36, gets higher with its text)
- radius: a number from 0 to 1000. Radius of the corners. A rectangle with one becomes a rounded rectangle.
- language: one of auto, plain, bash, cpp, csharp, css, go, html, java, javascript, json, php, python, rust, sql, typescript. Language the code is coloured as. New: "auto".
- lineNumbers: true or false. Lines are numbered.
- As described above: text, tone (new: "slate"), look (new: "outline"), fill (new: "#e1e4e5"), border (new: "#263c46"), borderWidth, borderStyle (new: "solid"), color (new: "#1a2233"), fontSize (new: 12.75), lineHeight (new: 1.5686), padding, opacity (new: 1), rotation (new: 0), url, locked, keepAspect, x, y, width, height.
Example: {"op":"add","type":"code","props":{"text":"let a = 1;","language":"javascript","lineNumbers":true}}

## code: Code (in docs, group blocks)
The text is shown as it is, without inline Markdown.
- text: a text, at most 20000 characters. The code.
- type: one of p, h1, h2, h3, bullet, number, check, quote, code, callout, toggle. Another kind of text block; the text stays.
- indent: a whole number from 0 to 6. How far it is moved in: more indented blocks below belong to it. New: 0.
- color: #rrggbb or one of gray, red, orange, yellow, green, blue, purple, pink. Colour of the text.
- bg: #rrggbb or one of gray, red, orange, yellow, green, blue, purple, pink. Background of the block.
Example: {"op":"add","type":"code","props":{"text":"let a = 1;"}}

## annotation: Annotation (on boards, group shapes, 50x50, as large as its text)
- fixedWidth: true or false. The width stays and the text wraps in it; else the object is as wide as its text. Set with width.
- number: a whole number from 1 to 9999. Number shown on the annotation.
- pointer: a list of 2, each a whole number from -20000 to 20000. Where the arrow points, [x, y] from the middle of the annotation. New: [72,0].
- author: a text, at most 80 characters. Name of who wrote the note.
- showAuthor: true or false. The name of the author shows on the note.
- As described above: text, tone, look (new: "outline"), fill (new: "#f0e2fc"), border (new: "#9333ea"), borderWidth (new: 2), borderStyle (new: "solid"), color (new: "#1a2233"), iconColor, icon, fontSize (new: 18), fontWeight, italic, underline, strike, textCode, highlight, align, verticalAlign, listStyle (new: "none"), fontFamily (new: "sans"), lineHeight (new: 1.3333), padding, opacity (new: 1), rotation (new: 0), url, locked, keepAspect, x, y, width, height.
Example: {"op":"add","type":"annotation","props":{"text":"Too small?","pointer":[-120,0]}}
```

### Discovery query

```json
{
  "types": [
    "line",
    "cross",
    "bracket",
    "cloud",
    "star"
  ]
}
```

```text
## line: Line (on boards, group shapes, 240x40)
A line by itself. To join two objects add a connector.
- tone: one of white, smoke, gray, slate, blue, indigo, purple, pink, mint, green, brown, crimson, red, orange, yellow. A colour of the palette. Sets fill, outline and text so they go together; prefer it to single colours. New: "slate".
- border: #rrggbb, transparent or a palette name. Outline colour (the line itself of lines and drawings). New: "#263c46".
- borderWidth: a number from 0 to 64. Width of the outline. New: 2.
- borderStyle: one of solid, dashed, dotted, none. Style of the outline. New: "solid".
- opacity: a number from 0 to 1. 1 is opaque, 0 cannot be seen. New: 1.
- rotation: a number from 0 to just under 360. Turn in degrees, from 0 to 359.9. Shapes turned by 90, 180 or 270 keep their text upright. New: 0.
- flipX: true or false. Mirrored left to right (the text is not).
- flipY: true or false. Mirrored top to bottom (the text is not).
- locked: true or false. A locked object cannot be changed until it is unlocked with locked: false.
- x: a number from -10000000 to 10000000. Left edge on the board, whatever the object is in.
- y: a number from -10000000 to 10000000. Top edge on the board.
- width: a number from 4 to 20000. Width.
- height: a number from 4 to 20000. Height. Objects that grow with their text may get higher.
Example: {"op":"add","type":"line","props":{"width":320,"height":4,"tone":"slate"}}

## cross: Cross (on boards, group shapes, 192x96)
- keepAspect: true or false. Keeps its proportions when a person resizes it.
- As described above: tone, border (new: "#e5484d"), borderWidth (new: 2), borderStyle (new: "solid"), opacity (new: 1), rotation (new: 0), flipX, flipY, locked, x, y, width, height.
Example: {"op":"add","type":"cross","props":{"width":48,"height":48,"tone":"red"}}

## bracket: Bracket (on boards, group shapes, 240x168, takes no connectors, gets higher with its text)
- text: a text, at most 10000 characters. The text. \n starts a new line. In a checklist, done lines begin with "[x] ".
- color: #rrggbb, transparent or a palette name. Colour of the text (of a wireframe component: its one colour). New: "#263c46".
- iconColor: #rrggbb, transparent or a palette name. Colour of the icon on the object; without it the colour of the text.
- icon: the name of an icon. Name of an icon, such as ShoppingCart; find them with discover {"group":"icons","query":"cart"}.
- fontSize: a number from 4 to 256. Text size in pixels. XS 13, S 15, M 18, L 21, XL 27, XXL 36. New: 18.
- fontWeight: one of 400, 500, 600, 700, 800. Weight of the text: 700 is bold.
- italic: true or false. Italic text.
- underline: true or false. Underlined text.
- strike: true or false. Text struck through.
- textCode: true or false. Monospace text.
- highlight: true or false. Text marked yellow.
- align: one of left, center, right. Where lines of text stand.
- verticalAlign: one of top, middle, bottom. Where the text stands from top to bottom.
- listStyle: one of none, bullet, number, check. Every line as an item of a list. In a checklist (check) done lines begin with "[x] ". New: "none".
- fontFamily: one of sans, serif, mono, roboto, montserrat, nunito, oswald, lora, playfair, slab, caveat. Font of the text. New: "sans".
- lineHeight: a number from 0.8 to 3. Distance of lines, as a multiple of the text size. New: 1.3333.
- padding: a number from 0 to 80. Room between the edge and the text.
- url: an address that starts with http:// or https://. Link of the object.
- As described above: tone (new: "slate"), border (new: "#263c46"), borderWidth (new: 2), borderStyle (new: "solid"), opacity (new: 1), rotation (new: 0), flipX, flipY, locked, keepAspect, x, y, width, height.
Example: {"op":"add","type":"bracket","props":{"text":"Bracket"}}

## cloud: Cloud (on boards, group shapes, 240x168, gets higher with its text)
- look: one of fill, outline, dash, transparent. How the colour is worn: fill (solid), outline (light fill with an outline), dash (dashed outline), transparent (no box). New: "outline".
- fill: #rrggbb, transparent or a palette name. Background. New: "#e1e4e5".
- As described above: text, tone (new: "slate"), border (new: "#263c46"), borderWidth (new: 2), borderStyle (new: "solid"), color (new: "#1a2233"), iconColor, icon, fontSize (new: 18), fontWeight, italic, underline, strike, textCode, highlight, align, verticalAlign, listStyle (new: "none"), fontFamily (new: "sans"), lineHeight (new: 1.3333), padding, opacity (new: 1), rotation (new: 0), flipX, flipY, url, locked, keepAspect, x, y, width, height.
Example: {"op":"add","type":"cloud","props":{"text":"Cloud"}}

## star: Star (on boards, group shapes, 240x168, gets higher with its text)
- As described above: text, tone (new: "slate"), look (new: "outline"), fill (new: "#e1e4e5"), border (new: "#263c46"), borderWidth (new: 2), borderStyle (new: "solid"), color (new: "#1a2233"), iconColor, icon, fontSize (new: 18), fontWeight, italic, underline, strike, textCode, highlight, align, verticalAlign, listStyle (new: "none"), fontFamily (new: "sans"), lineHeight (new: 1.3333), padding, opacity (new: 1), rotation (new: 0), flipX, flipY, url, locked, keepAspect, x, y, width, height.
Example: {"op":"add","type":"star","props":{"text":"Star"}}
```

### Discovery query

```json
{
  "types": [
    "card",
    "cardstack",
    "component-rectangle",
    "component-button",
    "component-link"
  ]
}
```

```text
## card: Card (on boards, group cards, 288x108, gets higher with its text)
In a cardstack give parent; its place there is an order (before, after, first, last), not coordinates.
- text: a text, at most 10000 characters. The text. \n starts a new line. In a checklist, done lines begin with "[x] ".
- tone: one of white, smoke, gray, slate, blue, indigo, purple, pink, mint, green, brown, crimson, red, orange, yellow. A colour of the palette. Sets fill, outline and text so they go together; prefer it to single colours.
- border: #rrggbb, transparent or a palette name. Outline colour (the line itself of lines and drawings). New: "#77949b".
- borderWidth: a number from 0 to 64. Width of the outline.
- borderStyle: one of solid, dashed, dotted, none. Style of the outline. New: "solid".
- color: #rrggbb, transparent or a palette name. Colour of the text (of a wireframe component: its one colour). New: "#263c46".
- fontSize: a number from 4 to 256. Text size in pixels. XS 13, S 15, M 18, L 21, XL 27, XXL 36. New: 18.
- fontWeight: one of 400, 500, 600, 700, 800. Weight of the text: 700 is bold.
- italic: true or false. Italic text.
- underline: true or false. Underlined text.
- strike: true or false. Text struck through.
- textCode: true or false. Monospace text.
- highlight: true or false. Text marked yellow.
- align: one of left, center, right. Where lines of text stand.
- verticalAlign: one of top, middle, bottom. Where the text stands from top to bottom.
- listStyle: one of none, bullet, number, check. Every line as an item of a list. In a checklist (check) done lines begin with "[x] ". New: "none".
- fontFamily: one of sans, serif, mono, roboto, montserrat, nunito, oswald, lora, playfair, slab, caveat. Font of the text. New: "sans".
- lineHeight: a number from 0.8 to 3. Distance of lines, as a multiple of the text size. New: 1.333.
- padding: a number from 0 to 80. Room between the edge and the text. New: 12.
- radius: a number from 0 to 1000. Radius of the corners. A rectangle with one becomes a rounded rectangle. New: 2.
- opacity: a number from 0 to 1. 1 is opaque, 0 cannot be seen. New: 1.
- url: an address that starts with http:// or https://. Link of the object.
- locked: true or false. A locked object cannot be changed until it is unlocked with locked: false.
- keepAspect: true or false. Keeps its proportions when a person resizes it.
- description: a text, at most 4000 characters. More text under the title.
- tags: a list of at most 10, each a text, not empty, at most 30 characters. Tags of the card.
- assignee: "me", a user name or a user id. Who the card is for: a user id, "me" or a user name of someone who can open the board.
- x: a number from -10000000 to 10000000. Left edge on the board, whatever the object is in.
- y: a number from -10000000 to 10000000. Top edge on the board.
- width: a number from 4 to 20000. Width.
- height: a number from 4 to 20000. Height. Objects that grow with their text may get higher.
Example: {"op":"add","type":"card","props":{"text":"Write the brief","tags":["copy"]}}

## card: Card (on kanban boards, group kanban)
parent is the id or the exact title of its list; without one the first list.
- title: a text, not empty, at most 500 characters. Title of the card.
- description: a text, at most 20000 characters. More text, Markdown works.
- labels: a list of at most 20, each a text, at most 60 characters. Labels on the card.
- members: a list of at most 20, each "me", a user name or a user id. Who the card is for.
- start: a date like 2026-05-31 or 2026-05-31T14:30. When it starts: YYYY-MM-DD, with a time YYYY-MM-DDTHH:MM.
- due: a date like 2026-05-31 or 2026-05-31T14:30. When it is due: YYYY-MM-DD, with a time YYYY-MM-DDTHH:MM.
- done: true or false. The card is done.
- archived: true or false. The card is in the archive, not on the board.
- cover: #rrggbb or one of green, yellow, orange, red, purple, blue, sky, lime, pink, gray. Colour on top of the card.
- checklist: a list of at most 100, each an object {text, done?}. The whole checklist when the card is added. Later use the type checklist_item, which keeps the other items.
Example: {"op":"add","type":"card","props":{"title":"Write the brief","due":"2026-05-31"}}

## cardstack: Card stack (on boards, group cards, 240x588, holds other objects)
Holds only cards, in a column.
- fill: #rrggbb, transparent or a palette name. Background. New: "#8d99a626".
- As described above: text, tone, border (new: "#c2c5ca"), borderWidth (new: 0), color (new: "#263c46"), fontSize (new: 18), fontWeight (new: "700"), italic, underline, strike, textCode, highlight, align, fontFamily (new: "sans"), lineHeight (new: 1.333), radius, opacity (new: 1), url, locked, keepAspect, x, y, width, height.
Example: {"op":"add","type":"cardstack","props":{"text":"To do"}}

## component-rectangle: Rectangle (on boards, group components, 240x168)
- look: one of fill, outline, dash, transparent. How the colour is worn: fill (solid), outline (light fill with an outline), dash (dashed outline), transparent (no box).
- icon: the name of an icon. Name of an icon, such as ShoppingCart; find them with discover {"group":"icons","query":"cart"}.
- rotation: a number from 0 to just under 360. Turn in degrees, from 0 to 359.9. Shapes turned by 90, 180 or 270 keep their text upright. New: 0.
- wireSize: one of s, m, l, xl. Size of the component; sets its text size and height. New: "m".
- As described above: text, tone, borderWidth, borderStyle (new: "solid"), color (new: "#263c46"), fontSize (new: 18), fontWeight, italic, underline, strike, textCode, highlight, align, verticalAlign, fontFamily (new: "sans"), lineHeight, padding, radius, opacity (new: 1), url, locked, keepAspect, x, y, width, height.
Example: {"op":"add","type":"component-rectangle","props":{"text":"Rectangle"}}

## component-button: Button (on boards, group components, 88x40, as large as its text)
- fixedWidth: true or false. The width stays and the text wraps in it; else the object is as wide as its text. Set with width.
- state: one of focused, disabled. State the component is drawn in; null is the normal one.
- As described above: text (new: "Button"), tone, look, borderWidth, borderStyle (new: "solid"), color (new: "#263c46"), icon, fontSize (new: 18), fontWeight, italic, underline, strike, textCode, highlight, align, verticalAlign, fontFamily (new: "sans"), lineHeight, padding, radius, opacity (new: 1), rotation (new: 0), url, locked, keepAspect, wireSize (new: "m"), x, y, width, height.
Example: {"op":"add","type":"component-button","props":{"text":"Save","tone":"blue","look":"fill","icon":"Check"}}

## component-link: Link (on boards, group components, 33x24, as large as its text)
- As described above: text (new: "Link"), tone, color (new: "#263c46"), icon, fontSize (new: 18), fontWeight, italic, underline, strike, textCode, highlight, align, verticalAlign, fontFamily (new: "sans"), lineHeight, padding, opacity (new: 1), rotation (new: 0), url, locked, keepAspect, fixedWidth, state, wireSize (new: "m"), x, y, width, height.
Example: {"op":"add","type":"component-link","props":{"text":"Link"}}
```

### Discovery query

```json
{
  "types": [
    "component-image",
    "component-input",
    "component-avatar",
    "component-circle",
    "component-checkbox"
  ]
}
```

```text
## component-image: Image placeholder (on boards, group components, 240x168)
- text: a text, at most 10000 characters. The text. \n starts a new line. In a checklist, done lines begin with "[x] ".
- tone: one of white, smoke, gray, slate, blue, indigo, purple, pink, mint, green, brown, crimson, red, orange, yellow. A colour of the palette. Sets fill, outline and text so they go together; prefer it to single colours.
- look: one of fill, outline, dash, transparent. How the colour is worn: fill (solid), outline (light fill with an outline), dash (dashed outline), transparent (no box). New: "fill".
- borderWidth: a number from 0 to 64. Width of the outline.
- borderStyle: one of solid, dashed, dotted, none. Style of the outline. New: "solid".
- color: #rrggbb, transparent or a palette name. Colour of the text (of a wireframe component: its one colour). New: "#e1e5ec".
- icon: the name of an icon. Name of an icon, such as ShoppingCart; find them with discover {"group":"icons","query":"cart"}.
- fontSize: a number from 4 to 256. Text size in pixels. XS 13, S 15, M 18, L 21, XL 27, XXL 36. New: 18.
- fontWeight: one of 400, 500, 600, 700, 800. Weight of the text: 700 is bold.
- italic: true or false. Italic text.
- underline: true or false. Underlined text.
- strike: true or false. Text struck through.
- textCode: true or false. Monospace text.
- highlight: true or false. Text marked yellow.
- align: one of left, center, right. Where lines of text stand.
- verticalAlign: one of top, middle, bottom. Where the text stands from top to bottom.
- fontFamily: one of sans, serif, mono, roboto, montserrat, nunito, oswald, lora, playfair, slab, caveat. Font of the text. New: "sans".
- lineHeight: a number from 0.8 to 3. Distance of lines, as a multiple of the text size.
- padding: a number from 0 to 80. Room between the edge and the text.
- radius: a number from 0 to 1000. Radius of the corners. A rectangle with one becomes a rounded rectangle.
- opacity: a number from 0 to 1. 1 is opaque, 0 cannot be seen. New: 1.
- rotation: a number from 0 to just under 360. Turn in degrees, from 0 to 359.9. Shapes turned by 90, 180 or 270 keep their text upright. New: 0.
- url: an address that starts with http:// or https://. Link of the object.
- locked: true or false. A locked object cannot be changed until it is unlocked with locked: false.
- keepAspect: true or false. Keeps its proportions when a person resizes it.
- wireSize: one of s, m, l, xl. Size of the component; sets its text size and height. New: "m".
- x: a number from -10000000 to 10000000. Left edge on the board, whatever the object is in.
- y: a number from -10000000 to 10000000. Top edge on the board.
- width: a number from 4 to 20000. Width.
- height: a number from 4 to 20000. Height. Objects that grow with their text may get higher.
Example: {"op":"add","type":"component-image","props":{"text":"Image placeholder"}}

## component-input: Text input (on boards, group components, 192x40)
- state: one of focused, error, disabled. State the component is drawn in; null is the normal one.
- caption: a text, at most 120 characters. Label above the component.
- placeholder: true or false. The text is a placeholder (grey).
- As described above: text, tone, borderWidth, borderStyle (new: "solid"), color (new: "#263c46"), icon, fontSize (new: 18), fontWeight, italic, underline, strike, textCode, highlight, align, verticalAlign, fontFamily (new: "sans"), lineHeight, padding, radius, opacity (new: 1), rotation (new: 0), url, locked, keepAspect, wireSize (new: "m"), x, y, width, height.
Example: {"op":"add","type":"component-input","props":{"text":"name@example.com","placeholder":true,"caption":"Email"}}

## component-avatar: Avatar (on boards, group components, 48x48)
- As described above: tone, look (new: "fill"), borderWidth, borderStyle (new: "solid"), color (new: "#e1e5ec"), icon, opacity (new: 1), rotation (new: 0), url, locked, keepAspect, wireSize (new: "m"), x, y, width, height.
Example: {"op":"add","type":"component-avatar","props":{"width":48,"height":48,"tone":"blue"}}

## component-circle: Circle (on boards, group components, 120x120)
- As described above: text, tone, look, borderWidth, borderStyle (new: "solid"), color (new: "#263c46"), icon, fontSize (new: 18), fontWeight, italic, underline, strike, textCode, highlight, align, verticalAlign, fontFamily (new: "sans"), lineHeight, padding, opacity (new: 1), rotation (new: 0), url, locked, keepAspect, wireSize (new: "m"), x, y, width, height.
Example: {"op":"add","type":"component-circle","props":{"text":"Circle"}}

## component-checkbox: Checkbox (on boards, group components, 102x32, as large as its text)
- fixedWidth: true or false. The width stays and the text wraps in it; else the object is as wide as its text. Set with width.
- state: one of disabled, mixed. State the component is drawn in; null is the normal one.
- checked: true or false. Ticked or switched on.
- As described above: text (new: "Checkbox"), tone, color (new: "#263c46"), fontSize (new: 18), fontWeight, italic, underline, strike, textCode, highlight, align, verticalAlign, fontFamily (new: "sans"), lineHeight, padding, opacity (new: 1), rotation (new: 0), url, locked, keepAspect, wireSize (new: "m"), caption, x, y, width, height.
Example: {"op":"add","type":"component-checkbox","props":{"text":"Checkbox"}}
```

### Discovery query

```json
{
  "types": [
    "component-radio",
    "component-dropdown",
    "component-tabs",
    "component-tabs-mobile",
    "component-tabs-vertical"
  ]
}
```

```text
## component-radio: Radio button (on boards, group components, 127x32, as large as its text)
- text: a text, at most 10000 characters. The text. \n starts a new line. In a checklist, done lines begin with "[x] ". New: "Radio button".
- tone: one of white, smoke, gray, slate, blue, indigo, purple, pink, mint, green, brown, crimson, red, orange, yellow. A colour of the palette. Sets fill, outline and text so they go together; prefer it to single colours.
- color: #rrggbb, transparent or a palette name. Colour of the text (of a wireframe component: its one colour). New: "#263c46".
- fontSize: a number from 4 to 256. Text size in pixels. XS 13, S 15, M 18, L 21, XL 27, XXL 36. New: 18.
- fontWeight: one of 400, 500, 600, 700, 800. Weight of the text: 700 is bold.
- italic: true or false. Italic text.
- underline: true or false. Underlined text.
- strike: true or false. Text struck through.
- textCode: true or false. Monospace text.
- highlight: true or false. Text marked yellow.
- align: one of left, center, right. Where lines of text stand.
- verticalAlign: one of top, middle, bottom. Where the text stands from top to bottom.
- fontFamily: one of sans, serif, mono, roboto, montserrat, nunito, oswald, lora, playfair, slab, caveat. Font of the text. New: "sans".
- lineHeight: a number from 0.8 to 3. Distance of lines, as a multiple of the text size.
- padding: a number from 0 to 80. Room between the edge and the text.
- opacity: a number from 0 to 1. 1 is opaque, 0 cannot be seen. New: 1.
- rotation: a number from 0 to just under 360. Turn in degrees, from 0 to 359.9. Shapes turned by 90, 180 or 270 keep their text upright. New: 0.
- url: an address that starts with http:// or https://. Link of the object.
- locked: true or false. A locked object cannot be changed until it is unlocked with locked: false.
- keepAspect: true or false. Keeps its proportions when a person resizes it.
- fixedWidth: true or false. The width stays and the text wraps in it; else the object is as wide as its text. Set with width.
- state: one of disabled. State the component is drawn in; null is the normal one.
- checked: true or false. Ticked or switched on.
- wireSize: one of s, m, l, xl. Size of the component; sets its text size and height. New: "m".
- caption: a text, at most 120 characters. Label above the component.
- x: a number from -10000000 to 10000000. Left edge on the board, whatever the object is in.
- y: a number from -10000000 to 10000000. Top edge on the board.
- width: a number from 4 to 20000. Width.
- height: a number from 4 to 20000. Height. Objects that grow with their text may get higher.
Example: {"op":"add","type":"component-radio","props":{"text":"Radio button"}}

## component-dropdown: Dropdown (on boards, group components, 192x40)
- borderWidth: a number from 0 to 64. Width of the outline.
- borderStyle: one of solid, dashed, dotted, none. Style of the outline. New: "solid".
- radius: a number from 0 to 1000. Radius of the corners. A rectangle with one becomes a rounded rectangle.
- state: one of focused, error, disabled. State the component is drawn in; null is the normal one.
- As described above: text, tone, color (new: "#263c46"), fontSize (new: 18), fontWeight, italic, underline, strike, textCode, highlight, align, verticalAlign, fontFamily (new: "sans"), lineHeight, padding, opacity (new: 1), rotation (new: 0), url, locked, keepAspect, wireSize (new: "m"), caption, x, y, width, height.
Example: {"op":"add","type":"component-dropdown","props":{"text":"Dropdown"}}

## component-tabs: Tabs (on boards, group components, 47x48, as large as its text)
- value: a whole number from 0 to 19. Which tab is selected, from 0. New: 0.
- options: a list of 1 to 20, each a text, not empty, at most 120 characters. Names of the tabs. New: ["Tab"].
- tabStyles: a list of at most 20, each an object {state? (normal | disabled), icon?, url?, bold?, italic?, underline?, strike?, textCode?, highlight?}. How each tab looks, in the order of options.
- As described above: tone, color (new: "#263c46"), fontSize (new: 18), fontWeight, italic, underline, strike, textCode, highlight, align, verticalAlign, fontFamily (new: "sans"), lineHeight, padding, opacity (new: 1), rotation (new: 0), url, locked, keepAspect, fixedWidth, wireSize (new: "m"), x, y, width, height.
Example: {"op":"add","type":"component-tabs","props":{"options":["Home","Prices"],"value":1}}

## component-tabs-mobile: Mobile tabs (on boards, group components, 40x58, as large as its text)
- As described above: tone, borderWidth, borderStyle (new: "solid"), color (new: "#263c46"), fontSize (new: 15), fontWeight, italic, underline, strike, textCode, highlight, align, verticalAlign, fontFamily (new: "sans"), lineHeight, padding, radius, opacity (new: 1), rotation (new: 0), url, locked, keepAspect, fixedWidth, value (new: 0), options (new: ["Tab"]), tabStyles, wireSize (new: "s"), x, y, width, height.
Example: {"op":"add","type":"component-tabs-mobile","props":{"options":["Home","Search","Me"],"value":0,"tabStyles":[{"icon":"House"},{"icon":"Search"},{"icon":"User"}]}}

## component-tabs-vertical: Vertical tabs (on boards, group components, 56x44, as large as its text)
- As described above: tone, color (new: "#263c46"), fontSize (new: 18), fontWeight, italic, underline, strike, textCode, highlight, align, verticalAlign, fontFamily (new: "sans"), lineHeight, padding, opacity (new: 1), rotation (new: 0), url, locked, keepAspect, fixedWidth, value (new: 0), options (new: ["Tab"]), tabStyles, wireSize (new: "m"), x, y, width, height.
Example: {"op":"add","type":"component-tabs-vertical","props":{"options":["Profile","Billing","Team"],"value":1}}
```

### Discovery query

```json
{
  "types": [
    "component-textarea",
    "component-lorem",
    "component-text-block",
    "component-slider",
    "component-progress"
  ]
}
```

```text
## component-textarea: Textarea (on boards, group components, 192x88)
- text: a text, at most 10000 characters. The text. \n starts a new line. In a checklist, done lines begin with "[x] ".
- tone: one of white, smoke, gray, slate, blue, indigo, purple, pink, mint, green, brown, crimson, red, orange, yellow. A colour of the palette. Sets fill, outline and text so they go together; prefer it to single colours.
- borderWidth: a number from 0 to 64. Width of the outline.
- borderStyle: one of solid, dashed, dotted, none. Style of the outline. New: "solid".
- color: #rrggbb, transparent or a palette name. Colour of the text (of a wireframe component: its one colour). New: "#263c46".
- icon: the name of an icon. Name of an icon, such as ShoppingCart; find them with discover {"group":"icons","query":"cart"}.
- fontSize: a number from 4 to 256. Text size in pixels. XS 13, S 15, M 18, L 21, XL 27, XXL 36. New: 18.
- fontWeight: one of 400, 500, 600, 700, 800. Weight of the text: 700 is bold.
- italic: true or false. Italic text.
- underline: true or false. Underlined text.
- strike: true or false. Text struck through.
- textCode: true or false. Monospace text.
- highlight: true or false. Text marked yellow.
- align: one of left, center, right. Where lines of text stand.
- verticalAlign: one of top, middle, bottom. Where the text stands from top to bottom.
- fontFamily: one of sans, serif, mono, roboto, montserrat, nunito, oswald, lora, playfair, slab, caveat. Font of the text. New: "sans".
- lineHeight: a number from 0.8 to 3. Distance of lines, as a multiple of the text size.
- padding: a number from 0 to 80. Room between the edge and the text.
- radius: a number from 0 to 1000. Radius of the corners. A rectangle with one becomes a rounded rectangle.
- opacity: a number from 0 to 1. 1 is opaque, 0 cannot be seen. New: 1.
- rotation: a number from 0 to just under 360. Turn in degrees, from 0 to 359.9. Shapes turned by 90, 180 or 270 keep their text upright. New: 0.
- url: an address that starts with http:// or https://. Link of the object.
- locked: true or false. A locked object cannot be changed until it is unlocked with locked: false.
- keepAspect: true or false. Keeps its proportions when a person resizes it.
- state: one of focused, error, disabled. State the component is drawn in; null is the normal one.
- wireSize: one of s, m, l, xl. Size of the component; sets its text size and height. New: "m".
- caption: a text, at most 120 characters. Label above the component.
- placeholder: true or false. The text is a placeholder (grey).
- x: a number from -10000000 to 10000000. Left edge on the board, whatever the object is in.
- y: a number from -10000000 to 10000000. Top edge on the board.
- width: a number from 4 to 20000. Width.
- height: a number from 4 to 20000. Height. Objects that grow with their text may get higher.
Example: {"op":"add","type":"component-textarea","props":{"text":"Textarea"}}

## component-lorem: Lorem text (on boards, group components, 300x100)
- As described above: text (new: "Lorem ipsum dolor sit amet, consectetur adipiscing elit."), tone, color (new: "#263c46"), fontSize (new: 18), fontWeight, italic, underline, strike, textCode, highlight, align, verticalAlign, fontFamily (new: "sans"), lineHeight, padding, opacity (new: 1), rotation (new: 0), url, locked, keepAspect, wireSize (new: "m"), x, y, width, height.
Example: {"op":"add","type":"component-lorem","props":{"text":"Lorem text"}}

## component-text-block: Text block (on boards, group components, 300x100)
- As described above: tone, color (new: "#263c46"), opacity (new: 1), rotation (new: 0), url, locked, keepAspect, wireSize (new: "m"), x, y, width, height.
Example: {"op":"add","type":"component-text-block","props":{"width":240,"height":80}}

## component-slider: Slider (on boards, group components, 192x18)
- value: a number from 0 to 100. Per cent. New: 50.
- As described above: tone, color (new: "#263c46"), opacity (new: 1), rotation (new: 0), url, locked, keepAspect, wireSize (new: "m"), caption, x, y, width, height.
Example: {"op":"add","type":"component-slider","props":{"value":60,"caption":"Volume"}}

## component-progress: Progress bar (on boards, group components, 192x16)
- As described above: tone, color (new: "#263c46"), opacity (new: 1), rotation (new: 0), url, locked, keepAspect, value (new: 50), wireSize (new: "m"), caption, x, y, width, height.
Example: {"op":"add","type":"component-progress","props":{"value":60,"caption":"Uploading"}}
```

### Discovery query

```json
{
  "types": [
    "component-overlay",
    "component-switch",
    "component-tooltip",
    "component-stars",
    "component-video"
  ]
}
```

```text
## component-overlay: Overlay (on boards, group components, 240x168)
Darkens what is under it; put it on a screen before the dialog that stands on it.
- tone: one of white, smoke, gray, slate, blue, indigo, purple, pink, mint, green, brown, crimson, red, orange, yellow. A colour of the palette. Sets fill, outline and text so they go together; prefer it to single colours.
- color: #rrggbb, transparent or a palette name. Colour of the text (of a wireframe component: its one colour). New: "#263c46".
- opacity: a number from 0 to 1. 1 is opaque, 0 cannot be seen. New: 1.
- rotation: a number from 0 to just under 360. Turn in degrees, from 0 to 359.9. Shapes turned by 90, 180 or 270 keep their text upright. New: 0.
- url: an address that starts with http:// or https://. Link of the object.
- locked: true or false. A locked object cannot be changed until it is unlocked with locked: false.
- keepAspect: true or false. Keeps its proportions when a person resizes it.
- wireSize: one of s, m, l, xl. Size of the component; sets its text size and height. New: "m".
- x: a number from -10000000 to 10000000. Left edge on the board, whatever the object is in.
- y: a number from -10000000 to 10000000. Top edge on the board.
- width: a number from 4 to 20000. Width.
- height: a number from 4 to 20000. Height. Objects that grow with their text may get higher.
Example: {"op":"add","type":"component-overlay","props":{"width":360,"height":640}}

## component-switch: Switch (on boards, group components, 48x28)
- state: one of disabled. State the component is drawn in; null is the normal one.
- checked: true or false. Ticked or switched on. New: true.
- As described above: tone, color (new: "#263c46"), opacity (new: 1), rotation (new: 0), url, locked, keepAspect, wireSize (new: "m"), x, y, width, height.
Example: {"op":"add","type":"component-switch","props":{"checked":true}}

## component-tooltip: Tooltip (on boards, group components, 68x38, as large as its text)
- text: a text, at most 10000 characters. The text. \n starts a new line. In a checklist, done lines begin with "[x] ". New: "Tooltip".
- icon: the name of an icon. Name of an icon, such as ShoppingCart; find them with discover {"group":"icons","query":"cart"}.
- fontSize: a number from 4 to 256. Text size in pixels. XS 13, S 15, M 18, L 21, XL 27, XXL 36. New: 15.
- fontWeight: one of 400, 500, 600, 700, 800. Weight of the text: 700 is bold.
- italic: true or false. Italic text.
- underline: true or false. Underlined text.
- strike: true or false. Text struck through.
- textCode: true or false. Monospace text.
- highlight: true or false. Text marked yellow.
- align: one of left, center, right. Where lines of text stand.
- verticalAlign: one of top, middle, bottom. Where the text stands from top to bottom.
- fontFamily: one of sans, serif, mono, roboto, montserrat, nunito, oswald, lora, playfair, slab, caveat. Font of the text. New: "sans".
- lineHeight: a number from 0.8 to 3. Distance of lines, as a multiple of the text size.
- padding: a number from 0 to 80. Room between the edge and the text.
- fixedWidth: true or false. The width stays and the text wraps in it; else the object is as wide as its text. Set with width.
- wireSize: one of xs, s, m, l. Size of the component; sets its text size and height. New: "s".
- arrow: one of top, right, bottom, left. Side the arrow of the tooltip is on. New: "bottom".
- As described above: tone, color (new: "#263c46"), opacity (new: 1), rotation (new: 0), url, locked, keepAspect, x, y, width, height.
Example: {"op":"add","type":"component-tooltip","props":{"text":"Tooltip"}}

## component-stars: Rating (on boards, group components, 96x16)
- value: a number from 0 to 5. Number of full stars. New: 4.
- caption: a text, at most 120 characters. Label above the component.
- As described above: tone, color (new: "#263c46"), opacity (new: 1), rotation (new: 0), url, locked, keepAspect, wireSize (new: "m"), x, y, width, height.
Example: {"op":"add","type":"component-stars","props":{"value":4}}

## component-video: Video placeholder (on boards, group components, 552x312)
- look: one of fill, outline, dash, transparent. How the colour is worn: fill (solid), outline (light fill with an outline), dash (dashed outline), transparent (no box). New: "fill".
- borderWidth: a number from 0 to 64. Width of the outline.
- borderStyle: one of solid, dashed, dotted, none. Style of the outline. New: "solid".
- radius: a number from 0 to 1000. Radius of the corners. A rectangle with one becomes a rounded rectangle.
- As described above: text, tone, color (new: "#e1e5ec"), icon, fontSize (new: 18), fontWeight, italic, underline, strike, textCode, highlight, align, verticalAlign, fontFamily (new: "sans"), lineHeight, padding, opacity (new: 1), rotation (new: 0), url, locked, keepAspect, wireSize (new: "m"), x, y, width, height.
Example: {"op":"add","type":"component-video","props":{"text":"Video placeholder"}}
```

### Discovery query

```json
{
  "types": [
    "component-map",
    "component-tag",
    "component-number",
    "device-plain",
    "device-window"
  ]
}
```

```text
## component-map: Map placeholder (on boards, group components, 240x168)
- text: a text, at most 10000 characters. The text. \n starts a new line. In a checklist, done lines begin with "[x] ".
- tone: one of white, smoke, gray, slate, blue, indigo, purple, pink, mint, green, brown, crimson, red, orange, yellow. A colour of the palette. Sets fill, outline and text so they go together; prefer it to single colours.
- look: one of fill, outline, dash, transparent. How the colour is worn: fill (solid), outline (light fill with an outline), dash (dashed outline), transparent (no box).
- borderWidth: a number from 0 to 64. Width of the outline.
- borderStyle: one of solid, dashed, dotted, none. Style of the outline. New: "solid".
- color: #rrggbb, transparent or a palette name. Colour of the text (of a wireframe component: its one colour). New: "#263c46".
- fontSize: a number from 4 to 256. Text size in pixels. XS 13, S 15, M 18, L 21, XL 27, XXL 36. New: 18.
- fontWeight: one of 400, 500, 600, 700, 800. Weight of the text: 700 is bold.
- italic: true or false. Italic text.
- underline: true or false. Underlined text.
- strike: true or false. Text struck through.
- textCode: true or false. Monospace text.
- highlight: true or false. Text marked yellow.
- align: one of left, center, right. Where lines of text stand.
- verticalAlign: one of top, middle, bottom. Where the text stands from top to bottom.
- fontFamily: one of sans, serif, mono, roboto, montserrat, nunito, oswald, lora, playfair, slab, caveat. Font of the text. New: "sans".
- lineHeight: a number from 0.8 to 3. Distance of lines, as a multiple of the text size.
- padding: a number from 0 to 80. Room between the edge and the text.
- radius: a number from 0 to 1000. Radius of the corners. A rectangle with one becomes a rounded rectangle.
- opacity: a number from 0 to 1. 1 is opaque, 0 cannot be seen. New: 1.
- rotation: a number from 0 to just under 360. Turn in degrees, from 0 to 359.9. Shapes turned by 90, 180 or 270 keep their text upright. New: 0.
- url: an address that starts with http:// or https://. Link of the object.
- locked: true or false. A locked object cannot be changed until it is unlocked with locked: false.
- keepAspect: true or false. Keeps its proportions when a person resizes it.
- wireSize: one of s, m, l, xl. Size of the component; sets its text size and height. New: "m".
- x: a number from -10000000 to 10000000. Left edge on the board, whatever the object is in.
- y: a number from -10000000 to 10000000. Top edge on the board.
- width: a number from 4 to 20000. Width.
- height: a number from 4 to 20000. Height. Objects that grow with their text may get higher.
Example: {"op":"add","type":"component-map","props":{"text":"Map placeholder"}}

## component-tag: Tag (on boards, group components, 47x30, as large as its text)
- icon: the name of an icon. Name of an icon, such as ShoppingCart; find them with discover {"group":"icons","query":"cart"}.
- fixedWidth: true or false. The width stays and the text wraps in it; else the object is as wide as its text. Set with width.
- As described above: text (new: "Tag"), tone, look (new: "fill"), borderWidth, borderStyle (new: "solid"), color (new: "#e1e5ec"), fontSize (new: 18), fontWeight, italic, underline, strike, textCode, highlight, align, verticalAlign, fontFamily (new: "sans"), lineHeight, padding, radius, opacity (new: 1), rotation (new: 0), url, locked, keepAspect, wireSize (new: "m"), x, y, width, height.
Example: {"op":"add","type":"component-tag","props":{"text":"Tag"}}

## component-number: Annotation number (on boards, group components, 36x36)
Without a text it takes the next number of the board.
- As described above: text, tone, color (new: "#263c46"), fontSize, fontWeight, italic, underline, strike, textCode, highlight, align, verticalAlign, fontFamily (new: "sans"), lineHeight, padding, opacity (new: 1), rotation (new: 0), url, locked, keepAspect, x, y, width, height.
Example: {"op":"add","type":"component-number","props":{"text":"Annotation number"}}

## device-plain: Plain frame (on boards, group frames, 960x600, holds other objects)
The text is its name, shown above it. Give its id or key as parent to what is on the screen, and keep 24 from its sides, 24 from its top and 24 from its bottom. Without a place things go there by themselves, on a phone one under another. fill is the colour of the screen.
- fill: #rrggbb, transparent or a palette name. Background. New: "#24b5a410".
- border: #rrggbb, transparent or a palette name. Outline colour (the line itself of lines and drawings). New: "#77949b".
- clip: true or false. What reaches over the edge is cut off.
- As described above: text, tone, borderWidth, color (new: "#263c46"), fontSize, fontWeight, italic, underline, strike, textCode, highlight, align, fontFamily (new: "sans"), lineHeight, opacity (new: 1), url, locked, keepAspect, x, y, width, height.
Example: {"op":"add","type":"device-plain","props":{"text":"Home page","fill":"#ffffff"}}

## device-window: Browser window (on boards, group frames, 1080x960, holds other objects)
The text is its name, shown above it. Give its id or key as parent to what is on the screen, and keep 24 from its sides, 64 from its top and 24 from its bottom. Without a place things go there by themselves, on a phone one under another. fill is the colour of the screen.
- As described above: text, tone, fill (new: "#24b5a410"), border (new: "#77949b"), borderWidth, color (new: "#263c46"), fontSize, fontWeight, italic, underline, strike, textCode, highlight, align, fontFamily (new: "sans"), lineHeight, opacity (new: 1), url, locked, keepAspect, x, y, width, height.
Example: {"op":"add","type":"device-window","props":{"text":"Home page","fill":"#ffffff"}}
```

### Discovery query

```json
{
  "types": [
    "device-iphone",
    "device-android",
    "device-tablet",
    "device-watch",
    "device-iphone-duo"
  ]
}
```

```text
## device-iphone: iPhone (on boards, group frames, 432x892, holds other objects)
The text is its name, shown above it. Give its id or key as parent to what is on the screen, and keep 24 from its sides, 76 from its top and 36 from its bottom. Without a place things go there by themselves, on a phone one under another. fill is the colour of the screen.
- text: a text, at most 10000 characters. The text. \n starts a new line. In a checklist, done lines begin with "[x] ".
- tone: one of white, smoke, gray, slate, blue, indigo, purple, pink, mint, green, brown, crimson, red, orange, yellow. A colour of the palette. Sets fill, outline and text so they go together; prefer it to single colours.
- fill: #rrggbb, transparent or a palette name. Background. New: "#24b5a410".
- border: #rrggbb, transparent or a palette name. Outline colour (the line itself of lines and drawings). New: "#77949b".
- borderWidth: a number from 0 to 64. Width of the outline.
- color: #rrggbb, transparent or a palette name. Colour of the text (of a wireframe component: its one colour). New: "#263c46".
- fontSize: a number from 4 to 256. Text size in pixels. XS 13, S 15, M 18, L 21, XL 27, XXL 36.
- fontWeight: one of 400, 500, 600, 700, 800. Weight of the text: 700 is bold.
- italic: true or false. Italic text.
- underline: true or false. Underlined text.
- strike: true or false. Text struck through.
- textCode: true or false. Monospace text.
- highlight: true or false. Text marked yellow.
- align: one of left, center, right. Where lines of text stand.
- fontFamily: one of sans, serif, mono, roboto, montserrat, nunito, oswald, lora, playfair, slab, caveat. Font of the text. New: "sans".
- lineHeight: a number from 0.8 to 3. Distance of lines, as a multiple of the text size.
- opacity: a number from 0 to 1. 1 is opaque, 0 cannot be seen. New: 1.
- url: an address that starts with http:// or https://. Link of the object.
- locked: true or false. A locked object cannot be changed until it is unlocked with locked: false.
- keepAspect: true or false. Keeps its proportions when a person resizes it.
- orientation: one of portrait, landscape. The way the device is held; turning it swaps its width and height. New: "portrait".
- statusBar: true or false. Shows the status bar. New: true.
- keyboard: true or false. Shows the keyboard.
- x: a number from -10000000 to 10000000. Left edge on the board, whatever the object is in.
- y: a number from -10000000 to 10000000. Top edge on the board.
- width: a number from 4 to 20000. Width.
- height: a number from 4 to 20000. Height. Objects that grow with their text may get higher.
Example: {"op":"add","type":"device-iphone","props":{"text":"Sign in","fill":"#ffffff"}}

## device-android: Android (on boards, group frames, 400x832, holds other objects)
The text is its name, shown above it. Give its id or key as parent to what is on the screen, and keep 24 from its sides, 64 from its top and 28 from its bottom. Without a place things go there by themselves, on a phone one under another. fill is the colour of the screen.
- As described above: text, tone, fill (new: "#24b5a410"), border (new: "#77949b"), borderWidth, color (new: "#263c46"), fontSize, fontWeight, italic, underline, strike, textCode, highlight, align, fontFamily (new: "sans"), lineHeight, opacity (new: 1), url, locked, keepAspect, orientation (new: "portrait"), statusBar (new: true), keyboard, x, y, width, height.
Example: {"op":"add","type":"device-android","props":{"text":"Sign in","fill":"#ffffff"}}

## device-tablet: Tablet (on boards, group frames, 912x1272, holds other objects)
The text is its name, shown above it. Give its id or key as parent to what is on the screen, and keep 56 from its sides, 64 from its top and 56 from its bottom. Without a place things go there by themselves, on a phone one under another. fill is the colour of the screen.
- As described above: text, tone, fill (new: "#24b5a410"), border (new: "#77949b"), borderWidth, color (new: "#263c46"), fontSize, fontWeight, italic, underline, strike, textCode, highlight, align, fontFamily (new: "sans"), lineHeight, opacity (new: 1), url, locked, keepAspect, orientation (new: "portrait"), statusBar (new: true), keyboard, x, y, width, height.
Example: {"op":"add","type":"device-tablet","props":{"text":"Sign in","fill":"#ffffff"}}

## device-watch: Watch (on boards, group frames, 240x432, holds other objects)
The text is its name, shown above it. Give its id or key as parent to what is on the screen, and keep 24 from its sides, 48 from its top and 32 from its bottom. Without a place things go there by themselves, on a phone one under another. fill is the colour of the screen.
- As described above: text, tone, fill (new: "#24b5a410"), border (new: "#77949b"), borderWidth, color (new: "#263c46"), fontSize, fontWeight, italic, underline, strike, textCode, highlight, align, fontFamily (new: "sans"), lineHeight, opacity (new: 1), url, locked, keepAspect, orientation (new: "portrait"), x, y, width, height.
Example: {"op":"add","type":"device-watch","props":{"text":"Watch"}}

## device-iphone-duo: Dual phone (on boards, group frames, 504x716, holds other objects)
The text is its name, shown above it. Give its id or key as parent to what is on the screen, and keep 24 from its sides, 72 from its top and 32 from its bottom. Without a place things go there by themselves, on a phone one under another. fill is the colour of the screen.
- fold: one of closed, open, half. State of the folding phone. New: "closed".
- As described above: text, tone, fill (new: "#24b5a410"), border (new: "#77949b"), borderWidth, color (new: "#263c46"), fontSize, fontWeight, italic, underline, strike, textCode, highlight, align, fontFamily (new: "sans"), lineHeight, opacity (new: 1), url, locked, keepAspect, orientation (new: "portrait"), statusBar (new: true), keyboard, x, y, width, height.
Example: {"op":"add","type":"device-iphone-duo","props":{"text":"Dual phone"}}
```

### Discovery query

```json
{
  "types": [
    "doc.p",
    "doc.h1",
    "doc.h2",
    "doc.h3",
    "doc.bullet"
  ]
}
```

```text
## p: Text (in docs, group blocks)
- text: a text, at most 20000 characters. The text, with inline Markdown: **bold**, *italic*, ~~struck~~, ==marked==, `code`, [words](https://...), [words]{color=red bg=yellow}, [Name](@user:<user id>), [Title](/app/board/<file id>).
- type: one of p, h1, h2, h3, bullet, number, check, quote, code, callout, toggle. Another kind of text block; the text stays.
- indent: a whole number from 0 to 6. How far it is moved in: more indented blocks below belong to it. New: 0.
- color: #rrggbb or one of gray, red, orange, yellow, green, blue, purple, pink. Colour of the text.
- bg: #rrggbb or one of gray, red, orange, yellow, green, blue, purple, pink. Background of the block.
Example: {"op":"add","type":"p","props":{"text":"A paragraph with a [link](https://example.com)."}}

## h1: Heading 1 (in docs, group blocks)
- As described above: text, type, indent (new: 0), color, bg.
Example: {"op":"add","type":"h1","props":{"text":"Plan"}}

## h2: Heading 2 (in docs, group blocks)
- As described above: text, type, indent (new: 0), color, bg.
Example: {"op":"add","type":"h2","props":{"text":"Goals"}}

## h3: Heading 3 (in docs, group blocks)
- As described above: text, type, indent (new: 0), color, bg.
Example: {"op":"add","type":"h3","props":{"text":"Details"}}

## bullet: Bulleted list (in docs, group blocks)
One block is one item. Sub-items are the same blocks with a larger indent.
- As described above: text, type, indent (new: 0), color, bg.
Example: {"op":"add","type":"bullet","props":{"text":"An item"}}
```

### Discovery query

```json
{
  "types": [
    "doc.number",
    "doc.check",
    "doc.quote",
    "doc.code",
    "doc.callout"
  ]
}
```

```text
## number: Numbered list (in docs, group blocks)
One block is one item; the numbers are counted by themselves.
- text: a text, at most 20000 characters. The text, with inline Markdown: **bold**, *italic*, ~~struck~~, ==marked==, `code`, [words](https://...), [words]{color=red bg=yellow}, [Name](@user:<user id>), [Title](/app/board/<file id>).
- type: one of p, h1, h2, h3, bullet, number, check, quote, code, callout, toggle. Another kind of text block; the text stays.
- indent: a whole number from 0 to 6. How far it is moved in: more indented blocks below belong to it. New: 0.
- color: #rrggbb or one of gray, red, orange, yellow, green, blue, purple, pink. Colour of the text.
- bg: #rrggbb or one of gray, red, orange, yellow, green, blue, purple, pink. Background of the block.
Example: {"op":"add","type":"number","props":{"text":"First step"}}

## check: To-do list (in docs, group blocks)
- checked: true or false. The task is done.
- As described above: text, type, indent (new: 0), color, bg.
Example: {"op":"add","type":"check","props":{"text":"Call the printer","checked":false}}

## quote: Quote (in docs, group blocks)
- As described above: text, type, indent (new: 0), color, bg.
Example: {"op":"add","type":"quote","props":{"text":"Words of somebody"}}

## code: Code (in docs, group blocks)
The text is shown as it is, without inline Markdown.
- text: a text, at most 20000 characters. The code.
- As described above: type, indent (new: 0), color, bg.
Example: {"op":"add","type":"code","props":{"text":"let a = 1;"}}

## callout: Callout (in docs, group blocks)
Without an icon it shows a light bulb.
- icon: an emoji. Emoji before the text.
- As described above: text, type, indent (new: 0), color, bg.
Example: {"op":"add","type":"callout","props":{"text":"Mind the date","icon":"⚠️"}}
```

### Discovery query

```json
{
  "types": [
    "doc.divider",
    "doc.toggle",
    "doc.image",
    "doc.board",
    "doc.table"
  ]
}
```

```text
## divider: Divider (in docs, group blocks)
- indent: a whole number from 0 to 6. How far it is moved in: more indented blocks below belong to it. New: 0.
Example: {"props":{},"op":"add","type":"divider"}

## toggle: Toggle list (in docs, group blocks)
What is in it are the more indented blocks after it.
- text: a text, at most 20000 characters. The text, with inline Markdown: **bold**, *italic*, ~~struck~~, ==marked==, `code`, [words](https://...), [words]{color=red bg=yellow}, [Name](@user:<user id>), [Title](/app/board/<file id>).
- type: one of p, h1, h2, h3, bullet, number, check, quote, code, callout, toggle. Another kind of text block; the text stays.
- open: true or false. The toggle shows what is in it. New: true.
- color: #rrggbb or one of gray, red, orange, yellow, green, blue, purple, pink. Colour of the text.
- bg: #rrggbb or one of gray, red, orange, yellow, green, blue, purple, pink. Background of the block.
- As described above: indent (new: 0).
Example: {"op":"add","type":"toggle","props":{"text":"More"}}

## image: Image (in docs, group blocks)
Get the media_id from add_image first, then add this block with it.
Its text is the alternative text.
- text: a text, at most 20000 characters. Alternative text of the picture.
- mediaId: a media_id from add_image. The uploaded picture: a media_id from add_image.
- width: a whole number from 10 to 100. Width of the picture in per cent of the page; without it its own size.
- align: one of left, center, right. Where a picture narrower than the page stands. New: "center".
- As described above: indent (new: 0).

## board: Board link (in docs, group blocks)
Shows another file of any kind inside the doc.
- boardId: the id or link of a file. Id of the file that is linked; it must be one the person can open.
- As described above: indent (new: 0).

## table: Table (in docs, group blocks)
For single cells, rows and columns of a table that exists use setCells, insertRows, deleteRows, moveRow and the same for columns.
- rows: a list of 1 to 100 rows, each a list of 1 to 12 texts of at most 2000 characters. All texts of the table: a list of rows, each a list of cells, all rows equally long. Inline Markdown works. New: [["","",""],["","",""],["","",""]].
- header: true or false. The first row is a header. New: true.
- headerCol: true or false. The first column is a header.
- fills: a list of at most 100, each a list of at most 12, each "", #rrggbb or one of gray, red, orange, yellow, green, blue, purple, pink. Background of the cells, shaped like rows.
- widths: a list of at most 12, each a whole number from 0 to 2000. Width of each column.
- setCells: a list of 1 to 1200, each an object {row, column, text}. Change some cells and leave the others.
- insertRows: an object {at, count?}. Put empty rows before row "at".
- deleteRows: an object {at, count?}. Delete rows from "at" on.
- moveRow: an object {from, to}. Move one row to another position.
- insertColumns: an object {at, count?}. Put empty columns before column "at".
- deleteColumns: an object {at, count?}. Delete columns from "at" on.
- moveColumn: an object {from, to}. Move one column to another position.
- As described above: indent (new: 0).
Example: {"op":"add","type":"table","props":{"rows":[["Name","Price"],["Tea","3"]],"header":true}}
```

### Discovery query

```json
{
  "types": [
    "doc.embed",
    "doc.file",
    "mindmap.topic",
    "kanban.list",
    "kanban.card"
  ]
}
```

```text
## embed: Embed (in docs, group blocks)
Shows a video or a page of a known service (YouTube, Vimeo, Loom, Figma, Google Docs and others); other addresses show as a link.
- url: an address that starts with https://. Address, starting with https://.
- indent: a whole number from 0 to 6. How far it is moved in: more indented blocks below belong to it. New: 0.
Example: {"op":"add","type":"embed","props":{"url":"https://www.youtube.com/watch?v=aqz-KE-bpKQ"}}

## file: File (in docs, group blocks)
Cannot be added by you. Files are attached by people in the app.
- mediaId: a media_id from add_image. The uploaded picture: a media_id from add_image.
- name: read only, a text, at most 190 characters. Name of the file.
- size: read only, a whole number from 0 to 100000000. Size of the file in bytes.
- As described above: indent (new: 0).

## topic: Topic (in mind maps, group topics)
parent is the topic it hangs on; without one the centre.
- text: a text, at most 2000 characters. The topic.
- note: a text, at most 20000 characters. A longer note behind the topic.
- collapsed: true or false. The branch is folded.
- task: true or false. The topic is a task with a tick box.
- done: true or false. The task is done.
- bold: true or false. Bold.
- color: #rrggbb. Colour of the branch.
- side: one of left, right. Side of the centre a main branch grows on, in the layout map.
- icon: an emoji. An emoji before the text.
- link: an address that starts with http:// or https://, without spaces, quotes or angle brackets. Address, starting with http:// or https://.
Example: {"op":"add","type":"topic","props":{"text":"Budget"}}

## list: List (on kanban boards, group kanban)
A column of cards.
- title: a text, not empty, at most 200 characters. Title of the list.
- color: #rrggbb or one of green, yellow, orange, red, purple, blue, sky, lime, pink, gray. Colour of the list.
- limit: a whole number from 0 to 999. Most cards it should hold, 0 for no limit. New: 0.
- collapsed: true or false. The list is folded.
Example: {"op":"add","type":"list","props":{"title":"Doing","limit":3}}

## card: Card (on kanban boards, group kanban)
parent is the id or the exact title of its list; without one the first list.
- title: a text, not empty, at most 500 characters. Title of the card.
- description: a text, at most 20000 characters. More text, Markdown works.
- labels: a list of at most 20, each a text, at most 60 characters. Labels on the card.
- members: a list of at most 20, each "me", a user name or a user id. Who the card is for.
- start: a date like 2026-05-31 or 2026-05-31T14:30. When it starts: YYYY-MM-DD, with a time YYYY-MM-DDTHH:MM.
- due: a date like 2026-05-31 or 2026-05-31T14:30. When it is due: YYYY-MM-DD, with a time YYYY-MM-DDTHH:MM.
- done: true or false. The card is done.
- archived: true or false. The card is in the archive, not on the board.
- cover: #rrggbb or one of green, yellow, orange, red, purple, blue, sky, lime, pink, gray. Colour on top of the card.
- checklist: a list of at most 100, each an object {text, done?}. The whole checklist when the card is added. Later use the type checklist_item, which keeps the other items.
Example: {"op":"add","type":"card","props":{"title":"Write the brief","due":"2026-05-31"}}
```

### Discovery query

```json
{
  "types": [
    "kanban.label",
    "kanban.checklist_item",
    "kanban.attachment",
    "form.short",
    "form.long"
  ]
}
```

```text
## label: Label (on kanban boards, group kanban)
- name: a text, at most 60 characters. Name of the label.
- color: #rrggbb or one of green, yellow, orange, red, purple, blue, sky, lime, pink, gray. Colour of the label. New: "gray".
Example: {"op":"add","type":"label","props":{"name":"Urgent","color":"red"}}

## checklist_item: Checklist item (on kanban boards, group kanban)
parent is the card.
- text: a text, not empty, at most 500 characters. The item.
- done: true or false. It is done.
Example: {"op":"add","type":"checklist_item","props":{"text":"Ask for a price"}}

## attachment: Attachment (on kanban boards, group kanban)
parent is the card.
- media_id: a media_id from add_image. The uploaded picture: a media_id from add_image.
- name: a text, at most 190 characters. Name shown for it.

## short: Short answer (in forms, group questions)
- title: a text, at most 300 characters. The question. New: "Untitled question".
- description: a text, at most 5000 characters. Help under the question.
- required: true or false. It must be answered.
- placeholder: a text, at most 200 characters. Grey text in the empty answer box.
- min: a whole number from 0 to 1000. Least characters.
- max: a whole number from 0 to 1000. Most characters.
- conditions: a list of at most 10, each an object {question, op (is | is_not | contains | not_contains | answered | empty | gt | lt), value?}. Shows this only when answers of earlier questions match. On a section it counts for the whole section.
- match: one of all, any. Whether all conditions must hold or any one. New: "all".
- type: one of short, long, choice, checkboxes, dropdown, scale, rating, grid, date, time, number, email, phone, url, file, hidden, section, text. Another type of question; what fits it is kept.
Example: {"op":"add","type":"short","props":{"title":"Your name","required":true}}

## long: Paragraph (in forms, group questions)
- min: a whole number from 0 to 20000. Least characters.
- max: a whole number from 0 to 20000. Most characters.
- As described above: title (new: "Untitled question"), description, required, placeholder, conditions, match (new: "all"), type.
Example: {"op":"add","type":"long","props":{"title":"What should we improve?"}}
```

### Discovery query

```json
{
  "types": [
    "form.choice",
    "form.checkboxes",
    "form.dropdown",
    "form.scale",
    "form.rating"
  ]
}
```

```text
## choice: Multiple choice (in forms, group questions)
- title: a text, at most 300 characters. The question. New: "Untitled question".
- description: a text, at most 5000 characters. Help under the question.
- required: true or false. It must be answered.
- options: a list of at most 100 texts of at most 500 characters. The answers to choose from: a list of texts. To keep answers given, send {"id":...,"label":...} for those that stay.
- shuffle: true or false. Every person sees the options in another order.
- other: true or false. Offers "Other" with a text of one's own.
- conditions: a list of at most 10, each an object {question, op (is | is_not | contains | not_contains | answered | empty | gt | lt), value?}. Shows this only when answers of earlier questions match. On a section it counts for the whole section.
- match: one of all, any. Whether all conditions must hold or any one. New: "all".
- type: one of short, long, choice, checkboxes, dropdown, scale, rating, grid, date, time, number, email, phone, url, file, hidden, section, text. Another type of question; what fits it is kept.
Example: {"op":"add","type":"choice","props":{"title":"How did you find us?","options":["A friend","Search"],"other":true}}

## checkboxes: Checkboxes (in forms, group questions)
- min: a whole number from 1 to 100. Least options ticked.
- max: a whole number from 1 to 100. Most options ticked.
- As described above: title (new: "Untitled question"), description, required, options, shuffle, other, conditions, match (new: "all"), type.
Example: {"op":"add","type":"checkboxes","props":{"title":"What do you use?","options":["Boards","Docs"]}}

## dropdown: Dropdown (in forms, group questions)
- As described above: title (new: "Untitled question"), description, required, options, shuffle, conditions, match (new: "all"), type.
Example: {"op":"add","type":"dropdown","props":{"title":"Country","options":["France","Spain"]}}

## scale: Linear scale (in forms, group questions)
- min: a whole number from 0 to 1. First point. New: 1.
- max: a whole number from 2 to 10. Last point. New: 5.
- minLabel: a text, at most 100 characters. Words under the first point.
- maxLabel: a text, at most 100 characters. Words under the last point.
- As described above: title (new: "Untitled question"), description, required, conditions, match (new: "all"), type.
Example: {"op":"add","type":"scale","props":{"title":"How likely is it?","min":1,"max":5,"minLabel":"Not at all","maxLabel":"Very"}}

## rating: Rating (in forms, group questions)
- max: a whole number from 3 to 10. Most stars. New: 5.
- As described above: title (new: "Untitled question"), description, required, conditions, match (new: "all"), type.
Example: {"op":"add","type":"rating","props":{"title":"How was it?","max":5}}
```

### Discovery query

```json
{
  "types": [
    "form.grid",
    "form.date",
    "form.time",
    "form.number",
    "form.email"
  ]
}
```

```text
## grid: Multiple choice grid (in forms, group questions)
- title: a text, at most 300 characters. The question. New: "Untitled question".
- description: a text, at most 5000 characters. Help under the question.
- required: true or false. It must be answered.
- rows: a list of at most 30 texts of at most 500 characters. The rows; each gets one answer: a list of texts. To keep answers given, send {"id":...,"label":...} for those that stay.
- columns: a list of at most 15 texts of at most 500 characters. The columns, the answers of every row: a list of texts. To keep answers given, send {"id":...,"label":...} for those that stay.
- conditions: a list of at most 10, each an object {question, op (is | is_not | contains | not_contains | answered | empty | gt | lt), value?}. Shows this only when answers of earlier questions match. On a section it counts for the whole section.
- match: one of all, any. Whether all conditions must hold or any one. New: "all".
- type: one of short, long, choice, checkboxes, dropdown, scale, rating, grid, date, time, number, email, phone, url, file, hidden, section, text. Another type of question; what fits it is kept.
Example: {"op":"add","type":"grid","props":{"title":"Rate each","rows":["Speed","Design"],"columns":["Bad","Good"]}}

## date: Date (in forms, group questions)
- As described above: title (new: "Untitled question"), description, required, conditions, match (new: "all"), type.
Example: {"op":"add","type":"date","props":{"title":"When?"}}

## time: Time (in forms, group questions)
- As described above: title (new: "Untitled question"), description, required, conditions, match (new: "all"), type.
Example: {"op":"add","type":"time","props":{"title":"At what time?"}}

## number: Number (in forms, group questions)
- placeholder: a text, at most 200 characters. Grey text in the empty answer box.
- min: a number. Lowest number taken.
- max: a number. Highest number taken.
- As described above: title (new: "Untitled question"), description, required, conditions, match (new: "all"), type.
Example: {"op":"add","type":"number","props":{"title":"How many people?","min":1}}

## email: Email (in forms, group questions)
- As described above: title (new: "Untitled question"), description, required, placeholder, conditions, match (new: "all"), type.
Example: {"op":"add","type":"email","props":{"title":"Email"}}
```

### Discovery query

```json
{
  "types": [
    "form.phone",
    "form.url",
    "form.file",
    "form.hidden",
    "form.section"
  ]
}
```

```text
## phone: Phone (in forms, group questions)
- title: a text, at most 300 characters. The question. New: "Untitled question".
- description: a text, at most 5000 characters. Help under the question.
- required: true or false. It must be answered.
- placeholder: a text, at most 200 characters. Grey text in the empty answer box.
- conditions: a list of at most 10, each an object {question, op (is | is_not | contains | not_contains | answered | empty | gt | lt), value?}. Shows this only when answers of earlier questions match. On a section it counts for the whole section.
- match: one of all, any. Whether all conditions must hold or any one. New: "all".
- type: one of short, long, choice, checkboxes, dropdown, scale, rating, grid, date, time, number, email, phone, url, file, hidden, section, text. Another type of question; what fits it is kept.
Example: {"op":"add","type":"phone","props":{"title":"Phone"}}

## url: Link (in forms, group questions)
- As described above: title (new: "Untitled question"), description, required, placeholder, conditions, match (new: "all"), type.
Example: {"op":"add","type":"url","props":{"title":"Your website"}}

## file: File upload (in forms, group questions)
- accept: a list of at most 5, each one of image, pdf, document, spreadsheet, presentation. Kinds of files taken; none named means all.
- maxFiles: a whole number from 1 to 10. Most files. New: 1.
- maxSize: a whole number from 1 to 10. Most MB a file. New: 10.
- As described above: title (new: "Untitled question"), description, required, conditions, match (new: "all"), type.
Example: {"op":"add","type":"file","props":{"title":"Your CV","accept":["pdf"]}}

## hidden: Hidden field (in forms, group questions)
Nobody sees it: it is filled from the link of the form.
- name: a letter, then letters, digits, _ . or - (at most 40 characters). The parameter of the link it is filled from: letters, digits, _ . - and a letter first.
- default: a text, at most 500 characters. Its value when the link has none.
- As described above: title (new: "Hidden field"), description, type.
Example: {"op":"add","type":"hidden","props":{"title":"Source","name":"source"}}

## section: Section (in forms, group questions)
Starts a new page. Questions after it belong to it.
- As described above: title (new: "Untitled section"), description, conditions, match (new: "all"), type.
Example: {"op":"add","type":"section","props":{"title":"About you"}}
```

### Discovery query

```json
{
  "types": [
    "form.text",
    "form.settings",
    "flowchart",
    "outline",
    "stickies"
  ]
}
```

```text
## text: Title and description (in forms, group questions)
A heading and a text between questions, nothing to answer.
- title: a text, at most 300 characters. The question. New: "Untitled title".
- description: a text, at most 5000 characters. Help under the question.
- conditions: a list of at most 10, each an object {question, op (is | is_not | contains | not_contains | answered | empty | gt | lt), value?}. Shows this only when answers of earlier questions match. On a section it counts for the whole section.
- match: one of all, any. Whether all conditions must hold or any one. New: "all".
- type: one of short, long, choice, checkboxes, dropdown, scale, rating, grid, date, time, number, email, phone, url, file, hidden, section, text. Another type of question; what fits it is kept.
Example: {"op":"add","type":"text","props":{"title":"Thank you","description":"Two more questions."}}

## settings: The form itself (in forms, group settings)
- title: a text, at most 300 characters. Title people see; without one the title of the file.
- description: a text, at most 5000 characters. Text under the title.
- closed: true or false. Takes no answers.
- closedMessage: a text, at most 2000 characters. Shown while it takes no answers.
- confirmation: a text, at most 2000 characters. Shown after somebody answered.
- submitLabel: a text, at most 40 characters. Text of the button that sends the answers.
- allowAnother: true or false. Offers to answer once more.
- progress: true or false. Shows how far one is, with sections.
- limit: a whole number from 1 to 1000000. Takes no more answers after this many; null for no limit.
- closeAt: a date and time like 2026-06-30T18:00:00Z. Takes no answers after this moment: 2026-06-30T18:00:00Z; null for never.
- oncePerBrowser: true or false. Does not ask again in a browser that answered.
- collectEmail: true or false. Asks for the email address.
- quiet: true or false. The owner is not told about new answers.
- color: #rrggbb or one of green, yellow, orange, red, purple, blue, sky, lime, pink, gray. Colour of the form.
- redirect: an address that starts with https:// and has a host name (no IP address or localhost). Page opened after answering, https:// with a host name, in place of the confirmation.
- sendCopy: true or false. Offers people a copy by email; needs collectEmail or a question of type email.
- banner: a media_id from add_image. Picture on top: a media_id from add_image (png, jpeg, webp, gif).
Example: {"op":"update","id":"file","props":{"confirmation":"Thank you!","progress":true}}

## flowchart: Flowchart (on boards, group generators)
Laid out by itself. The ids of the steps are keys for the operations after it; with a key of its own they are "<key>.<id>".
- nodes: a list of 1 to 200, each an object {id, label?, shape? (process | decision | start | end | data | database | note), tone? (a palette name)}. The steps.
- edges: a list of at most 400, each an object {from, to, label?}. The arrows.
- direction: one of TB, LR. TB is downwards, LR to the right. New: "TB".
Example: {"op":"add","type":"flowchart","props":{"nodes":[{"id":"a","label":"Order","shape":"start"},{"id":"b","label":"Paid?","shape":"decision"},{"id":"c","label":"Ship"}],"edges":[{"from":"a","to":"b"},{"from":"b","to":"c","label":"yes"}]}}

## outline: Mind map from an outline (on boards, group generators)
- text: a text, at most 200000 characters. One topic a line, two spaces deeper for a topic under another; the first line is the centre.
Example: {"op":"add","type":"outline","props":{"text":"Launch\n  Budget\n    Print\n  People"}}

## outline: Outline (in mind maps, group generators)
Becomes topics under parent. The quickest way to add a branch.
- text: a text, at most 200000 characters. One topic a line, two spaces deeper for a topic under another.
Example: {"op":"add","type":"outline","props":{"text":"Budget\n  Print\n  Travel\nPeople"}}

## stickies: Sticky notes (on boards, group generators)
- notes: a list of 1 to 200, each an object {text, tone? (a palette name)}. The notes, laid out in a grid.
Example: {"op":"add","type":"stickies","props":{"notes":[{"text":"Fast","tone":"yellow"},{"text":"Cheap","tone":"green"}]}}
```

### Discovery query

```json
{
  "types": [
    "template",
    "doc.markdown",
    "doc.columns",
    "mindmap.outline",
    "connector"
  ]
}
```

```text
## template: Template (on boards, group generators)
Puts everything of the template on the board.
- template_id: a text, not empty, at most 120 characters. Id of a template of a board, from discover {"group":"templates"}.

## markdown: Markdown (in docs, group generators)
Becomes blocks. The quickest way to write much text.
- text: a text, at most 500000 characters. Markdown: headings, lists, tasks, tables, quotes, code.
Example: {"op":"add","type":"markdown","props":{"text":"## Goals\n\n- Ship in May\n- [ ] Ask Ann"}}

## columns: Columns (in docs, group generators)
Adds blocks side by side, one empty paragraph a column. Put a block into the first column with parent "<id or key of the columns>.0", into the next with ".1".
- columns: a whole number from 2 to 4. How many columns. New: 2.
Example: {"op":"add","type":"columns","props":{"columns":2}}

## outline: Outline (in mind maps, group generators)
Becomes topics under parent. The quickest way to add a branch.
- text: a text, at most 200000 characters. One topic a line, two spaces deeper for a topic under another.
Example: {"op":"add","type":"outline","props":{"text":"Budget\n  Print\n  Travel\nPeople"}}

## connector: Connector (on boards, group connectors)
Changing an end or the line clears a route a person made by hand.
A bracket and a group take no ends.
- from: the id or key of an object, or {"x": number, "y": number}. Where it starts: the id or key of an object, or {"x":0,"y":0} for an end in empty space.
- to: the id or key of an object, or {"x": number, "y": number}. Where it ends: the id or key of an object, or {"x":0,"y":0} for an end in empty space.
- fromSide: one of top, right, bottom, left. Side of the object the start is held at; null lets the line choose.
- toSide: one of top, right, bottom, left. Side of the object the end is held at; null lets the line choose.
- text: a text, at most 1000 characters. Text on the line.
- line: one of elbow, sharp, curved, straight. The way the line runs: elbow (right angles, round corners), sharp (right angles), curved, straight. New: "elbow".
- startHead: one of none, arrow, arrowclosed, circle, diamond, bar, crow, one-many, zero-one, zero-many, fork. What is at the start. New: "none".
- endHead: one of none, arrow, arrowclosed, circle, diamond, bar, crow, one-many, zero-one, zero-many, fork. What is at the end: arrowclosed is the usual full arrow. New: "arrowclosed".
- dash: one of solid, dashed, dotted. Style of the line. New: "solid".
- tone: one of white, smoke, gray, slate, blue, indigo, purple, pink, mint, green, brown, crimson, red, orange, yellow. Colour of the line, from the palette.
- stroke: #rrggbb or a palette name. Colour of the line. New: "#77949b".
- strokeWidth: a number from 1 to 12. Width of the line. New: 4.
- opacity: a number from 0 to 1. 1 is opaque. New: 1.
- radius: a number from 0 to 64. Radius of the corners of an elbow line. New: 8.
- curvature: a number from 0 to 1. How far a curved line swings out. New: 0.25.
- hops: true or false. Hops over the lines it crosses. New: true.
- hopStyle: one of gap, arc. How it hops. New: "gap".
- animated: true or false. The line moves.
- fontSize: a number from 4 to 256. Size of the text. New: 14.
- labelBold: true or false. Bold text.
- labelItalic: true or false. Italic text.
- labelColor: #rrggbb, transparent or a palette name. Colour of the text.
- labelBackground: #rrggbb, transparent or a palette name. Background of the text.
- labelT: a number from 0 to 1. Where on the line the text stands: 0 is the start, 1 the end. New: 0.5.
- labelWidth: a number from 20 to 4000. Width the text wraps in.
- labels: a list of at most 20, each an object {id?, text, t, width?}. More texts along the line.
- bends: a list of at most 32, each an object {x, y}. Points a straight or curved line is bent at, each measured from its share of the way between the two ends.
- sourceAt: an object {x, y}. Point of the object the start is held at, as shares of its width and height.
- targetAt: an object {x, y}. Point of the object the end is held at, as shares of its width and height.
Example: {"op":"add","type":"connector","props":{"from":"a","to":"b","text":"yes"}}
```

### Discovery query

```json
{
  "types": [
    "doc.settings",
    "mindmap.settings",
    "settings"
  ]
}
```

```text
## settings: The doc itself (in docs, group settings)
- markdown: a text, at most 500000 characters. The whole doc as Markdown: replaces what is there, blocks that did not change keep their comments. Needs revision.

## settings: The mind map itself (in mind maps, group settings)
- layout: one of map, right, left, down. The way it grows: map is to both sides. New: "map".
- style: one of colorful, mono, outline. Colours of the branches. New: "colorful".
Example: {"op":"update","id":"file","props":{"layout":"right"}}

## settings: The board itself (on boards, group settings)
- background: #rrggbb. Colour of the canvas.
- gridStyle: one of dots, lines, cross, none. How the grid is drawn. New: "dots".
- gridSize: a whole number from 4 to 96. Distance of the grid.
- font: one of default, serif, mono, rounded, hand, roboto, montserrat, oswald, lora, playfair, slab. Font of texts that have none of their own. New: "default".
- theme: the id of a colour theme, or "". Id of a colour theme of the workspace (discover {"group":"themes"}); "" is the workspace's default.
- rulers: true or false. Shows the rulers.
- snapToGrid: true or false. Objects snap to the grid when a person moves them.
- guides: an object {x?, y?}. Lines to align objects on.
Example: {"op":"update","id":"file","props":{"gridStyle":"lines","background":"#f7f9fc"}}

## settings: The form itself (in forms, group settings)
- title: a text, at most 300 characters. Title people see; without one the title of the file.
- description: a text, at most 5000 characters. Text under the title.
- closed: true or false. Takes no answers.
- closedMessage: a text, at most 2000 characters. Shown while it takes no answers.
- confirmation: a text, at most 2000 characters. Shown after somebody answered.
- submitLabel: a text, at most 40 characters. Text of the button that sends the answers.
- allowAnother: true or false. Offers to answer once more.
- progress: true or false. Shows how far one is, with sections.
- limit: a whole number from 1 to 1000000. Takes no more answers after this many; null for no limit.
- closeAt: a date and time like 2026-06-30T18:00:00Z. Takes no answers after this moment: 2026-06-30T18:00:00Z; null for never.
- oncePerBrowser: true or false. Does not ask again in a browser that answered.
- collectEmail: true or false. Asks for the email address.
- quiet: true or false. The owner is not told about new answers.
- color: #rrggbb or one of green, yellow, orange, red, purple, blue, sky, lime, pink, gray. Colour of the form.
- redirect: an address that starts with https:// and has a host name (no IP address or localhost). Page opened after answering, https:// with a host name, in place of the confirmation.
- sendCopy: true or false. Offers people a copy by email; needs collectEmail or a question of type email.
- banner: a media_id from add_image. Picture on top: a media_id from add_image (png, jpeg, webp, gif).
Example: {"op":"update","id":"file","props":{"confirmation":"Thank you!","progress":true}}
```
