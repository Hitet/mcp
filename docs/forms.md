# Build surveys and manage public forms

[Hitet MCP](../README.md) · [Connection guide](setup.md) · [Argument conventions](../README.md#using-the-json-examples)

Start with a draft. Check the order and conditions with `get_file`, then preview the form in Hitet before publishing. A public response link can be used by people outside your workspace. [Read and export responses](responses.md) separately.

[create_form](#create_form) · [add_form_questions](#add_form_questions) · [update_form_question](#update_form_question) · [update_form](#update_form)

## create_form

**Create a conditional feedback survey**

> Draft a reader survey. Ask for a 1–5 score. If the score is below 4, ask what could improve. Keep it unpublished.

```json
{
  "title": "Reader feedback",
  "publish": false,
  "questions": [
    {
      "type": "scale",
      "title": "Issue score",
      "min": 1,
      "max": 5,
      "min_label": "Poor",
      "max_label": "Excellent",
      "required": true
    },
    {
      "type": "long",
      "title": "What could improve?",
      "show_if": {
        "question": "Issue score",
        "op": "lt",
        "value": "4"
      }
    }
  ]
}
```

The result includes the file link. Publishing also returns a respondent link. Conditions reference an earlier question. In this example 3 shows the follow-up and 4 skips it. Test both paths. A condition on a section controls that page.

<details>
<summary>Input fields and accepted values</summary>

Required fields apply within their parent object. `[]` denotes each array item.

| Field | Required | Type or choices | Notes |
| --- | --- | --- | --- |
| `description` | No | string | Shown under the title on the form |
| `publish` | No | boolean | Make the public link so people can answer (default false: publish later with update_form) |
| `questions` | No | array of object | — |
| `questions[].accept` | No | array of `image`, `pdf`, `document`, `spreadsheet`, `presentation` | file: the kinds of file it takes (every kind when not given) |
| `questions[].columns` | No | array of string | grid: the columns |
| `questions[].default` | No | string | hidden: the value kept when the link gives none (one line) |
| `questions[].description` | No | string | Help text under the title |
| `questions[].max` | No | number | short, long: most characters; number: highest value; checkboxes: most picks; scale: last point, 2 to 10 (default 5); rating: stars, 3 to 10 (default 5) |
| `questions[].max_files` | No | number | file: most files in one answer (default 1) |
| `questions[].max_label` | No | string | scale: words under the last point |
| `questions[].max_size` | No | number | file: largest file in MB (default 10) |
| `questions[].min` | No | number | short, long: fewest characters; number: lowest value; checkboxes: fewest picks; scale: first point, 0 or 1 (default 1) |
| `questions[].min_label` | No | string | scale: words under the first point |
| `questions[].name` | No | string | hidden: the link parameter that fills it (a letter, then letters, digits, _ . or -, up to 40), such as utm_source; empty for its id. Never put personal details in links |
| `questions[].options` | No | array of string | choice, checkboxes, dropdown: the answers to pick from |
| `questions[].other` | No | boolean | choice, checkboxes: also offer "Other" with a box for their own answer |
| `questions[].placeholder` | No | string | Hint shown in an empty answer box |
| `questions[].required` | No | boolean | — |
| `questions[].rows` | No | array of string | grid: the rows, each answered with one column |
| `questions[].show_if` | No | object | Show this question (or this whole section) only when the answer to an earlier question matches |
| `questions[].show_if.op` | No | `is`, `is_not`, `contains`, `not_contains`, `answered`, `empty`, `gt`, `lt` | is (the default with a value), is_not, contains, not_contains, answered (the default without a value), empty, gt (more than), lt (less than) |
| `questions[].show_if.question` | Yes | string | Id or exact title of an earlier question |
| `questions[].show_if.value` | No | string | The text of an option of a choice question, or the text, number, date (YYYY-MM-DD) or time (HH:MM) to compare with |
| `questions[].shuffle` | No | boolean | choice, checkboxes, dropdown: show the options in a random order |
| `questions[].title` | Yes | string | The question; for a section or text item, its heading |
| `questions[].type` | Yes | `short`, `long`, `choice`, `checkboxes`, `dropdown`, `scale`, `rating`, `grid`, `date`, `time`, `number`, `email`, `phone`, `url`, `file`, `hidden`, `section`, `text` | short: one line of text; long: a paragraph; choice: pick one; checkboxes: pick any; dropdown: pick one from a menu; scale: a linear scale such as 1 to 5; rating: stars; grid: one choice per row; date; time; number; email; phone; url: a link; file: people upload files (on Pro and Team when plans apply; see accept, max_files, max_size); hidden: never shown, filled from the form's link (?name=value, such as utm_source) or its default; section: starts a new page with this heading; text: a heading and description with nothing to answer |
| `title` | Yes | string | — |
| `workspace_id` | No | string | Defaults to the personal workspace |

</details>

## add_form_questions

**Insert questions or a new page**

> After the improvement question, add a Next issue page and a topic poll with an Other option.

```json
{
  "form_id": "FORM_ID",
  "after": "What could improve?",
  "questions": [
    {
      "type": "section",
      "title": "Next issue"
    },
    {
      "type": "choice",
      "title": "Next topic",
      "options": [
        "Interviews",
        "Tutorials"
      ],
      "other": true
    }
  ]
}
```

Omit `after` to append. A `section` starts a page. A `text` item adds explanatory copy without collecting an answer. Use IDs when question titles repeat.

<details>
<summary>Input fields and accepted values</summary>

Required fields apply within their parent object. `[]` denotes each array item.

| Field | Required | Type or choices | Notes |
| --- | --- | --- | --- |
| `after` | No | string | Question id or exact title to add them after; defaults to the end |
| `form_id` | Yes | string | Form id, its Hitet link or its public link |
| `questions` | Yes | array of object | — |
| `questions[].accept` | No | array of `image`, `pdf`, `document`, `spreadsheet`, `presentation` | file: the kinds of file it takes (every kind when not given) |
| `questions[].columns` | No | array of string | grid: the columns |
| `questions[].default` | No | string | hidden: the value kept when the link gives none (one line) |
| `questions[].description` | No | string | Help text under the title |
| `questions[].max` | No | number | short, long: most characters; number: highest value; checkboxes: most picks; scale: last point, 2 to 10 (default 5); rating: stars, 3 to 10 (default 5) |
| `questions[].max_files` | No | number | file: most files in one answer (default 1) |
| `questions[].max_label` | No | string | scale: words under the last point |
| `questions[].max_size` | No | number | file: largest file in MB (default 10) |
| `questions[].min` | No | number | short, long: fewest characters; number: lowest value; checkboxes: fewest picks; scale: first point, 0 or 1 (default 1) |
| `questions[].min_label` | No | string | scale: words under the first point |
| `questions[].name` | No | string | hidden: the link parameter that fills it (a letter, then letters, digits, _ . or -, up to 40), such as utm_source; empty for its id. Never put personal details in links |
| `questions[].options` | No | array of string | choice, checkboxes, dropdown: the answers to pick from |
| `questions[].other` | No | boolean | choice, checkboxes: also offer "Other" with a box for their own answer |
| `questions[].placeholder` | No | string | Hint shown in an empty answer box |
| `questions[].required` | No | boolean | — |
| `questions[].rows` | No | array of string | grid: the rows, each answered with one column |
| `questions[].show_if` | No | object | Show this question (or this whole section) only when the answer to an earlier question matches |
| `questions[].show_if.op` | No | `is`, `is_not`, `contains`, `not_contains`, `answered`, `empty`, `gt`, `lt` | is (the default with a value), is_not, contains, not_contains, answered (the default without a value), empty, gt (more than), lt (less than) |
| `questions[].show_if.question` | Yes | string | Id or exact title of an earlier question |
| `questions[].show_if.value` | No | string | The text of an option of a choice question, or the text, number, date (YYYY-MM-DD) or time (HH:MM) to compare with |
| `questions[].shuffle` | No | boolean | choice, checkboxes, dropdown: show the options in a random order |
| `questions[].title` | Yes | string | The question; for a section or text item, its heading |
| `questions[].type` | Yes | `short`, `long`, `choice`, `checkboxes`, `dropdown`, `scale`, `rating`, `grid`, `date`, `time`, `number`, `email`, `phone`, `url`, `file`, `hidden`, `section`, `text` | short: one line of text; long: a paragraph; choice: pick one; checkboxes: pick any; dropdown: pick one from a menu; scale: a linear scale such as 1 to 5; rating: stars; grid: one choice per row; date; time; number; email; phone; url: a link; file: people upload files (on Pro and Team when plans apply; see accept, max_files, max_size); hidden: never shown, filled from the form's link (?name=value, such as utm_source) or its default; section: starts a new page with this heading; text: a heading and description with nothing to answer |

</details>

## update_form_question

**Edit or reorder one question**

> Add Case studies to the topic poll and make it required. Keep the existing choices.

```json
{
  "form_id": "FORM_ID",
  "question": "Next topic",
  "options": [
    "Interviews",
    "Tutorials",
    "Case studies"
  ],
  "required": true
}
```

Send the complete replacement set for options, rows or columns. Unchanged option text retains its answers. Use `move_before` with a target ID, title or `end`. An empty `show_if` object removes a condition. **Deleting a question hides its past answers.** Check the response history first.

<details>
<summary>Input fields and accepted values</summary>

Required fields apply within their parent object. `[]` denotes each array item.

| Field | Required | Type or choices | Notes |
| --- | --- | --- | --- |
| `accept` | No | array of `image`, `pdf`, `document`, `spreadsheet`, `presentation` | file: the kinds of file it takes (every kind when not given) |
| `columns` | No | array of string | grid: the columns |
| `default` | No | string | hidden: the value kept when the link gives none (one line) |
| `delete` | No | boolean | Delete the question |
| `description` | No | string | Help text under the title |
| `form_id` | Yes | string | Form id, its Hitet link or its public link |
| `max` | No | number | short, long: most characters; number: highest value; checkboxes: most picks; scale: last point, 2 to 10 (default 5); rating: stars, 3 to 10 (default 5) |
| `max_files` | No | number | file: most files in one answer (default 1) |
| `max_label` | No | string | scale: words under the last point |
| `max_size` | No | number | file: largest file in MB (default 10) |
| `min` | No | number | short, long: fewest characters; number: lowest value; checkboxes: fewest picks; scale: first point, 0 or 1 (default 1) |
| `min_label` | No | string | scale: words under the first point |
| `move_before` | No | string | Move it in front of this question (id or exact title), or "end" |
| `name` | No | string | hidden: the link parameter that fills it (a letter, then letters, digits, _ . or -, up to 40), such as utm_source; empty for its id. Never put personal details in links |
| `options` | No | array of string | choice, checkboxes, dropdown: the answers to pick from |
| `other` | No | boolean | choice, checkboxes: also offer "Other" with a box for their own answer |
| `placeholder` | No | string | Hint shown in an empty answer box |
| `question` | Yes | string | Question id or exact title |
| `required` | No | boolean | — |
| `rows` | No | array of string | grid: the rows, each answered with one column |
| `show_if` | No | object | Replaces the conditions that show this question; {} shows it always |
| `show_if.op` | No | `is`, `is_not`, `contains`, `not_contains`, `answered`, `empty`, `gt`, `lt` | is (the default with a value), is_not, contains, not_contains, answered (the default without a value), empty, gt (more than), lt (less than) |
| `show_if.question` | No | string | Id or exact title of an earlier question |
| `show_if.value` | No | string | The text of an option of a choice question, or the text, number, date (YYYY-MM-DD) or time (HH:MM) to compare with |
| `shuffle` | No | boolean | choice, checkboxes, dropdown: show the options in a random order |
| `title` | No | string | New title |
| `type` | No | `short`, `long`, `choice`, `checkboxes`, `dropdown`, `scale`, `rating`, `grid`, `date`, `time`, `number`, `email`, `phone`, `url`, `file`, `hidden`, `section`, `text` | short: one line of text; long: a paragraph; choice: pick one; checkboxes: pick any; dropdown: pick one from a menu; scale: a linear scale such as 1 to 5; rating: stars; grid: one choice per row; date; time; number; email; phone; url: a link; file: people upload files (on Pro and Team when plans apply; see accept, max_files, max_size); hidden: never shown, filled from the form's link (?name=value, such as utm_source) or its default; section: starts a new page with this heading; text: a heading and description with nothing to answer |

</details>

## update_form

**Change settings and control publication**

> Cap the reader survey at 100 responses, add a thank-you message and show progress. Leave publication unchanged.

```json
{
  "form_id": "FORM_ID",
  "settings": {
    "limit": 100,
    "progress": true,
    "confirmation": "Thank you for helping us choose the next issue."
  }
}
```

`title` names the file. `form_title` controls the heading respondents see. Once approved, send `publish: true` to go live. Use `settings.accepting: false` to pause collection or `publish: false` to take the form down. **Resetting the link invalidates the old URL**, including links you already distributed.

```json
{
  "form_id": "FORM_ID",
  "settings": {
    "accepting": false,
    "closed_message": "This survey is closed. Thanks for reading!"
  }
}
```

<details>
<summary>Input fields and accepted values</summary>

Required fields apply within their parent object. `[]` denotes each array item.

| Field | Required | Type or choices | Notes |
| --- | --- | --- | --- |
| `description` | No | string | Shown under the title; empty to remove it |
| `form_id` | Yes | string | Form id, its Hitet link or its public link |
| `form_title` | No | string | The title people see on the form; empty to show the file name |
| `publish` | No | boolean | true makes the public link so people can answer; false takes the form down |
| `reset_link` | No | boolean | Give the form a new public link: the old one stops working |
| `settings` | No | object | — |
| `settings.accepting` | No | boolean | false stops taking responses |
| `settings.allow_another` | No | boolean | Offer to submit another response |
| `settings.close_at` | No | string | Stop taking responses at this moment, ISO 8601 such as 2026-06-30T18:00:00Z (UTC when no zone is given); empty for never |
| `settings.closed_message` | No | string | Shown when the form is not taking responses |
| `settings.collect_email` | No | boolean | Ask each person for their email address |
| `settings.color` | No | string | Accent colour: green, yellow, orange, red, purple, blue, sky, lime, pink, gray; empty for the default |
| `settings.confirmation` | No | string | Shown after someone submits |
| `settings.limit` | No | number | Stop after this many responses; 0 for no limit |
| `settings.notify` | No | boolean | Tell the owner about new responses (on by default) |
| `settings.once_per_browser` | No | boolean | Take one response per browser |
| `settings.progress` | No | boolean | Show a progress bar on forms with sections |
| `settings.redirect` | No | string | A secure web page (https://) people go to after submitting instead of the confirmation; empty for the confirmation |
| `settings.send_copy` | No | boolean | Let people ask for a copy of their answers by email (needs collect_email or an email question) |
| `settings.submit_label` | No | string | Text of the submit button (40 characters at most) |
| `title` | No | string | The file name |

</details>
