---
name: account-research
description: Start research on a Key Account and follow it to the end. Use when the user says "refresh Acme", "any new signals at Acme", "dig into the last 6 months at Acme", "build a prep packet for my Acme meeting", or "build the first brief on Acme".
user-invocable: true
argument-hint: "[company and what to research]"
---

# Account research

Research runs take minutes and work in the background. Each one uses credits.

## Pick the kind

- `refresh`: new signals since the last refresh, and an update to the latest brief. Only one refresh per account runs at a time.
- `signal_sweep`: signals over a longer window. Set `period` to `monthly`, `trailing_3m` or `trailing_6m`, or `custom` with `window_start` and `window_end`.
- `prep_packet`: a meeting prep packet. Pass `meeting_input`: who the meeting is with, when, and why.
- `first_brief`: the first full brief, only for an account with no brief yet.

## Steps

1. Find the account with `search_key_accounts`.
2. Tell the user that the run uses credits. Call `start_account_research` with `account` and `kind`.
3. A run that can cost more than 100 credits shows its cost in a form. A first brief always shows a form, because alkemy has no estimate for it. Let the user answer it.
4. The result has a `run_id`. Tell the user the run started and roughly how long it takes: a few minutes, longer for a first brief.
5. When the user asks, call `get_research_run` with the `run_id`. On `completed` or `partial`, give the `summary`, then read the new results with `list_signals`, `get_brief` or `get_prep_packet`. On `failed`, give the `error`. A failed prep packet is refunded.

## Rules

- Do not start a second run of the same kind on the same account while one runs.
- Do not call `get_research_run` in a tight loop. Check again only when the user asks, or after a few minutes.
