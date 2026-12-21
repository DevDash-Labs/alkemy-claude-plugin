---
name: grid-outreach
description: Find companies or people that fit a description, research them, and run email outreach to them from the user's mailbox. Use when the user says "find 20 Series B fintechs and email their heads of sales", "build a list of ...", "research these companies", or "email the people in this grid".
user-invocable: true
argument-hint: "[who to find and what to say]"
---

# Grid outreach

A grid is a table in alkemy. Each row is a company or a person. Each question column is researched for every row. This flow uses credits and sends email, so the user confirms each paid step and approves every send.

Read the alkemy-guardrails skill first. The gridiq skill has the details of each grid tool and its forms.

## 1. Build the grid

1. If the user names a grid, call `list_grids` and `get_grid`. Otherwise call `create_grid` with:
   - `name` and `objective` from the user's words.
   - `entity_type` (company or person).
   - `row_target`: the number of rows the user wants. Ask if the user did not say.
   - `rows` and `row_source` `import` when the user gave the list. Otherwise `row_source` `discovery`.
2. `create_grid` answers `needs_answers` with a cost form. Show it, and continue with the user's answer, as the gridiq skill says.

## 2. Research

1. Call `suggest_grid_columns` with the grid's objective. Offer 2 to 4 of the drafted questions that help the outreach. Let the user pick.
2. Add them with `change_grid` (action `add_columns`), then call `run_grid_research`. Both show the cost first.
3. Follow progress with `get_grid_run_status`. Read results with `read_grid_rows` or `query_grid`.
4. If the people have no email, call `find_grid_emails`. It uses credits and shows a form.

## 3. Write

1. Call `set_up_grid_outreach`. Its form asks for mailbox access, the goal and the writing guide.
2. Call `write_grid_outreach` with action `draft`.
3. Call `get_grid_outreach` with action `review`. Show the user some emails in full.
4. Apply changes with `write_grid_outreach`: `edit` for one person, `rewrite` with a `note` for many, `skip` for people to leave out, `mark_ready` when the user says they are fine.

## 4. Send

1. Call `prepare_grid_outreach_send` with action `approve` (or `schedule` or `send_now`).
2. Show the full emails in chat. The user approves the exact text in the form.
3. Call `send_grid_outreach` with the `plan_id`.
4. Later, call `get_grid_outreach` with action `status` or `read` for replies. Use `manage_grid_outreach` to `pause`, `resume`, `stop` or `sync`.

## Rules

- Never answer a cost form or an approval form for the user.
- Pause, resume or stop running outreach only when the user asks.
- Daily send limits apply. If a send stops at a limit, say when the rest will go.
- If the daily credit checkpoint asks "Keep going?", stop when the user says stop. The work that already ran is saved.
