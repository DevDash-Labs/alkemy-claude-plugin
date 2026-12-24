---
name: grid-outreach
description: Find companies or people that fit a description, research them, and run email outreach to them from the user's mailbox. Use when the user says "find 20 Series B fintechs and email their heads of sales", "build a list of ...", "research these companies", or "email the people in this grid".
user-invocable: true
argument-hint: "[who to find and what to say]"
---

# Grid outreach

A grid is a table in alkemy. Each row is a company or a person. Each question column is researched for every row. This flow sends email, so the user approves every send.

Read the alkemy-guardrails skill first. The gridiq skill has the details of each grid tool and its forms.

## 1. Build the grid

1. If the user names a grid, call `list_grids` and `get_grid`. Otherwise call `create_grid` with:
   - `name` and `objective` from the user's words.
   - `entity_type` (company or person).
   - `row_target`: the number of rows the user wants. Ask if the user did not say.
   - `rows` and `row_source` `import` when the user gave the list. Otherwise `row_source` `discovery`.
2. If `create_grid` answers `needs_answers`, show the form and continue with the user's answer, as the gridiq skill says.

## 2. Research

1. Call `suggest_grid_columns` with the grid's objective. Offer 2 to 4 of the drafted questions that help the outreach. Let the user pick.
2. Add them with `change_grid` (action `add_columns`), then call `run_grid_research`. It shows the rows and questions in a form first.
3. Follow progress with `get_grid_run_status`. Read results with `read_grid_rows` or `query_grid`.
4. If the people have no email, call `find_grid_emails`. It shows a form.

## 3. Write

1. Call `set_up_grid_outreach`. Its form asks for mailbox access, the goal and the writing guide.
2. Call `write_grid_outreach` with action `draft`.
3. Call `get_grid_outreach` with action `review`. Show the user some emails in full.
4. Apply changes with `write_grid_outreach`: `edit` for one person, `rewrite` with a `note` for many, `skip` for people to leave out, `mark_ready` when the user says they are fine.

## 4. Files and images (only when the user asks)

1. To add a file the user gave, call `upload_project_file`. The file is a JPEG, PNG, GIF, WebP or PDF of at most 5 MB.
   - For a public https link the user gave, pass it as `image_url`.
   - Otherwise, give the user the returned `app_url` or `upload_url`. In a terminal, run `upload_command` only for a file the user named.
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
