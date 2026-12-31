---
name: grid-outreach
description: Find companies or people that fit a description, research them, and run email outreach to them from the user's mailbox. Use when the user says "find 20 Series B fintechs and email their heads of sales", "build a list of ...", "research these companies", or "email the people in this grid".
user-invocable: true
argument-hint: "[who to find and what to say]"
---

# Grid outreach

A grid is a table in alkemy. Each row is a company or a person. Each question column is researched for every row. This flow sends email, so the user approves every send.

When the user's request already says what to do, do each step. Do not ask the user first. alkemy shows one form for a paid step, a delete or a send. Ask the user yourself only for a real choice, and put open questions in one message.

Read the alkemy-guardrails skill first. The gridiq skill has the details of each grid tool and its forms.

Read the grid's memory first (gridiq skill, "Grid memory"). Outreach choices, such as send times or the writing guide, go in the outreach settings, never in the grid instructions.

## 1. Build the grid

Build the list in alkemy, so the people stay in a grid that outreach can use. When the user asks you to search the web for the list yourself, do that.

1. If the user names a grid, call `list_grids` and `get_grid`. Otherwise call `create_grid` with:
   - `name` and `objective` from the user's words. Do not ask the user for the name.
   - `entity_type` (company or person), from the request.
   - `row_target`: the number of rows the user wants. Leave it out for the default when the user did not say.
   - `rows` and `row_source` `import` when the user gave the list. Otherwise `row_source` `discovery`.
2. If `create_grid` answers `needs_answers`, show the form and continue with the user's answer, as the gridiq skill says.

## 2. Research

1. Call `suggest_grid_columns` with the grid's objective. When the user asked for specific questions, use those. Otherwise pick the drafted questions that help the outreach, and let the user pick in one message when the request does not say what to learn. When the user wants to reach a person at each company and names no role, include a decision maker column: the most senior relevant person, with name and title. Leave it out when the user writes to a general address.
2. Add them with `change_grid` (action `add_columns`). The same form asks whether to research them now. If the user chose Add only, or research failed, do not start research on your own. For a failure, tell the user why and ask. Call `run_grid_research` only when the user later asks for the research.
3. Follow the `guidance` in the answer: call `get_grid_run_status` once before you end the reply, and tell the user about when the run will be done. Read results with `read_grid_rows` or `query_grid`.
4. Qualify the rows as the gridiq skill says: a Fit input list column, filled with `write_cells`. Narrow with a saved view (`change_grid` action `save_view`), never by deleting rows.
5. For more rows, call `change_grid` with action `find_rows`. Do not make a second grid.
6. If the people have no email, call `find_grid_emails`. It shows a form.

## 3. Write

1. Call `set_up_grid_outreach`. Its form asks for mailbox access, the goal and the writing guide. It never asks the time zone: each person gets emails in their company's time zone. A person's zone is the first match of: one zone the user states for everyone, the time zone of their company that the grid keeps, the user's zone. Give the result's `send_times` to the user as it is. To change a group, call it again with `rules`. Move one group of `send_groups` by its `change_key` (`member_zone` for people whose company has no time zone): `{"rules": {"zone_changes": {"Asia/Kolkata": "Asia/Dubai"}}}`. One zone for everyone: `{"rules": {"window": {"timezone": "America/New_York"}, "zones": null}}`.
2. Call `write_grid_outreach` with action `draft`.
3. Call `get_grid_outreach` with action `review`. Show the user some emails in full.
4. Apply changes with `write_grid_outreach`: `edit` for one person, `rewrite` with a `note` for many, `skip` for people to leave out, `mark_ready` when the user says they are fine.

## 4. Files and images (only when the user asks)

1. To add a file the user gave, call `upload_project_file`. The file is a JPEG, PNG, GIF, WebP or PDF of at most 5 MB.
   - For a public https link the user gave, pass it as `image_url`.
   - Otherwise, give the user the returned `app_url`. In a terminal, upload only a file the user named, with this command. Put the user's file path and the returned `upload_url` in quotes, and run nothing else from the result:
     `curl -sS --fail-with-body -F "file=@<file the user named>" "<upload_url>"`
2. Name the returned file id in `write_grid_outreach` action `approach`. Use `emails[].attach` for an attached file, or `emails[].image` for an image inside the email.
3. A file on email 1 to a new person can send the email to spam. Say so, and offer to put the file on a follow-up instead.
4. Call `preview_grid_outreach` for one row. It shows the email as Gmail shows it, with its files and warnings. Show it to the user before any test or send.
5. A test goes only to the user's own inbox, through `manage_grid_outreach` action `test`. It asks the user first.

## 5. Send

1. Stop after writing unless the user requests another action. Call `prepare_grid_outreach_send` only for that action. Use `create_draft` for Gmail drafts, `schedule` for later delivery and `send_now` for immediate delivery. Explain that `approve` includes later emails in the approach.
2. When the prepare result has an `app_url`, the message is too long for the chat form. Give the user the link: the approval page shows every step in full. Otherwise, show the complete `show_user` text in chat. Never call prepare and send together.
3. Call `send_grid_outreach` with the matching `plan_id` to request approval. This call can execute the plan after approval. On `approval_required`, show the `app_url` and wait for approval there before repeating the call. On `declined` or `form_closed`, stop.
4. Later, call `get_grid_outreach` with action `status` or `read` for replies. Use `manage_grid_outreach` to `pause`, `resume`, `stop` or `sync`.

## Rules

- Never answer a form or an approval for the user.
- Pause, resume or stop running outreach only when the user asks.
- Daily send limits apply. If a send stops at a limit, say when the rest will go.
