# Migration from the December 15 tool set

[Current tools](tools.md) · [Updated examples](https://github.com/Hitet/mcp-examples/blob/main/README.md)

| Previous calls | Current approach |
| --- | --- |
| create_board, create_doc, create_mindmap, create_kanban, create_form | create_file with kind and title. Use content for Markdown or an outline and operations for structured elements. |
| add_to_board, append_to_doc, add_to_mindmap | edit_file with id and ordered operations. Use parent for a branch. |
| add_kanban_cards, update_kanban_card | Add cards under list IDs. Move cards and update individual checklist items by ID. |
| add_form_questions, update_form_question | Add or update questions via edit_file. Convert show_if to a conditions array. |
| update_form | Update id file for settings. Use closed instead of inverted accepting, and null for no response limit. Use publish_form for publication or link rotation. |
| list_recent | list_files with view recent |
 
Search, workspace listing, file reads and response tools keep their names. Refresh your client tool list. Fetch the current revision and full item IDs before writing. A failed operation cancels the entire edit batch.
