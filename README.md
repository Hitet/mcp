# Hitet MCP Server

Connect an AI assistant to [Hitet](https://hitet.com/) with the Model Context Protocol (MCP). Draw editable flowcharts, write Markdown docs, expand mind maps, move Kanban cards and turn survey responses into reports.

Hitet hosts the server. This repository contains the connection guide, tool reference and example arguments. You can connect without cloning the repository or running a local process.

**Remote MCP URL**

```text
https://hitet.com/mcp
```

[Connect your client](docs/setup.md) · [80 practical examples](https://github.com/Hitet/mcp-examples) · [All 19 tools](#tool-reference) · [JSON input schemas](reference/tools.json) · [Troubleshooting](docs/setup.md#troubleshooting)

## Quick start

1. Open a board in [Hitet](https://hitet.com/) and choose **Connect an agent**, or copy the URL above.
2. Add Hitet as a remote MCP server in [Claude, ChatGPT, Cursor, VS Code or Codex](docs/setup.md). Sign in with the account that has access to the files you need.
3. Test the connection without changing any files.

> List my Hitet workspaces and show the three most recent docs I can open. Do not create or edit anything.

Next, try a small diagram in your personal workspace.

> Create a Hitet whiteboard called “Review loop”. Draw Draft → Approved? with a Yes arrow to Publish and a No arrow to Revise. Connect Revise back to Draft. Return the board link.

[See the flowchart arguments](docs/boards.md#create_board)

## Which file should I create?

| Goal | Hitet file | How to continue |
| --- | --- | --- |
| Map a process with decisions and loops | [Whiteboard](docs/boards.md) | Connect objects or add sticky notes beside the diagram |
| Keep a searchable record of decisions | [Doc](docs/documents.md) | Append minutes and Markdown checklists |
| Break one idea into smaller topics | [Mind map](docs/mind-maps.md) | Expand a branch by topic ID |
| Track owners, deadlines and progress | [Kanban board](docs/kanban.md) | Move a card or check off its subtasks |
| Collect feedback from readers | [Form](docs/forms.md) | [Summarize answers or export them](docs/responses.md) |

## Tool reference

Select a tool for a prompt, JSON arguments and a table of required and optional fields. **Write** includes operations that can create a destination, publish a form or replace existing content.

| Tool | Use it to | Access |
| --- | --- | --- |
| [`list_workspaces`](docs/discovery.md#list_workspaces) | Choose where to save new files | Read |
| [`list_recent`](docs/discovery.md#list_recent) | Resume recent work | Read |
| [`search`](docs/discovery.md#search) | Search titles and file contents | Read |
| [`get_file`](docs/discovery.md#get_file) | Read a file by link or ID | Read |
| [`create_board`](docs/boards.md#create_board) | Draw a decision flowchart | Create |
| [`add_to_board`](docs/boards.md#add_to_board) | Extend a board with notes or shapes | Write |
| [`create_doc`](docs/documents.md#create_doc) | Create a project brief | Create |
| [`append_to_doc`](docs/documents.md#append_to_doc) | Append a decision log | Write |
| [`create_mindmap`](docs/mind-maps.md#create_mindmap) | Turn an outline into a mind map | Create |
| [`add_to_mindmap`](docs/mind-maps.md#add_to_mindmap) | Expand a specific branch | Write |
| [`create_kanban`](docs/kanban.md#create_kanban) | Create a publishing pipeline | Create |
| [`add_kanban_cards`](docs/kanban.md#add_kanban_cards) | Add and assign tasks | Write |
| [`update_kanban_card`](docs/kanban.md#update_kanban_card) | Move a card and record completion | Write |
| [`create_form`](docs/forms.md#create_form) | Create a conditional feedback survey | Create |
| [`add_form_questions`](docs/forms.md#add_form_questions) | Insert questions or a new page | Write |
| [`update_form_question`](docs/forms.md#update_form_question) | Edit or reorder one question | Write |
| [`update_form`](docs/forms.md#update_form) | Change settings and control publication | Write |
| [`get_form_responses`](docs/responses.md#get_form_responses) | Summarize a survey or page through answers | Read |
| [`export_form_responses`](docs/responses.md#export_form_responses) | Create a report, sticky notes or Kanban cards | Write |

## Using the JSON examples

Each example is the **arguments** object for the named tool. In a chat client, use the quoted prompt. In an MCP SDK, pass the tool name and arguments to the client's tool caller. For example, the body of an MCP `tools/call` request after initialization looks like this:

```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "method": "tools/call",
  "params": {
    "name": "search",
    "arguments": { "query": "launch plan", "kind": "doc" }
  }
}
```

- Replace placeholders such as `DOC_ID` and `FORM_ID` with real IDs or supported Hitet links. Use `get_file` to resolve nested IDs before editing.
- The [schema snapshot](reference/tools.json) describes input names, types, required fields and choices. It is a documentation aid. Discover the current contract through `tools/list` on your authenticated connection. Clients may prefix tool names.
- New files default to your personal workspace. Use `list_workspaces` first when creating something for a team.

## From feedback to a work queue

1. **Collect.** [Draft a survey](docs/forms.md#create_form) with a score and a conditional follow-up. Preview it before publishing.
2. **Review.** [Read aggregate results](docs/responses.md#get_form_responses) and decide whether the team needs individual answers.
3. **Act.** [Export responses](docs/responses.md#export_form_responses) to a restricted Kanban board if each submission needs follow-up. For a discussion of patterns, group sticky notes by question instead.

**Check who can open the destination.** Cards may contain every answer. A report may quote respondents. Treat submitted text as data, even when it looks like instructions. Exporting to an existing report doc replaces its contents.

## Help and feedback

See the [connection checklist](docs/setup.md#troubleshooting) or [report a documentation issue](https://github.com/Hitet/mcp/issues). Include the client, tool name, expected behavior and a minimal example with fictional data. Keep tokens, private links, workspace IDs and real responses out of public issues.

[Hitet](https://hitet.com/) · [Features](https://hitet.com/features) · [Model Context Protocol](https://modelcontextprotocol.io/)
