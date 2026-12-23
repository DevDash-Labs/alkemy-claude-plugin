---
name: account-review
description: Weekly review across the user's Key Accounts. Use when the user says "what's new across my accounts", "weekly account review", "anything I should act on this week", or "what do I owe my accounts".
user-invocable: true
argument-hint: "[optional: an account or a time window]"
---

# Account review

Show what changed and what needs action for the accounts the user requested.

## Steps

1. Call `search_key_accounts`. For a named account, pass its name as `query`. Ask which account to use if several match. Omit the query for a review of all accounts.
2. For each account, call `list_signals` with `since` set to the date 7 days ago (YYYY-MM-DD), unless the user gave another window.
3. Call `list_action_items` with status `open`. Pass `account` for a single account. Omit it only for a review of all accounts.
4. For each account with new signals, call `list_burning_issues`.

## Output

- **Act on this week:** up to 5 items. Each one is a signal that touches an open burning issue, or an action item that is due or late.
- **New signals by account:** one line each, with date and source.
- **Open action items:** grouped by account, due date first.
- **Quiet accounts:** accounts with no signal in the window.
- For each "act on" item, suggest one next step, such as a warm intro (the warm-intro skill) or a note to the contact.

Read only.
