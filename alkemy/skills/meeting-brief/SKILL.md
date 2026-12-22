---
name: meeting-brief
description: One-page brief before a meeting with a Key Account. Use when the user says "prep me for Acme", "brief me on Acme", "I meet Acme at 2pm", or "what should I know before my call with Acme".
user-invocable: true
argument-hint: "[company or meeting]"
---

# Meeting brief

Give the user one page they can read in two minutes before the meeting.

## Steps

1. Find the account. Call `search_key_accounts` with the company name from "$ARGUMENTS". If several accounts match, ask the user which one. If none match, say so and offer `create_key_account`.
2. Read the brief. Call `get_brief` with the account.
3. Read what is open. Call `list_burning_issues` and `list_action_items` (status `open`) for the account.
4. Read what changed. Call `list_signals` for the account, newest first, for the last 30 days.
5. Read who is in the room. Call `list_people` for the account. If the user named attendees, call `list_people` with each name as `query`.
6. Find warm intros. Call `search_network` with `company` set to the account name.
7. Read prep packets. Call `list_prep_packets`. If one is for this meeting, call `get_prep_packet`. If none is, offer to build one: the account-research skill starts it with `kind` `prep_packet`.
8. Read the last call. Call `list_calls` with `limit` 1. If there is one, call `get_call`.

## Output

- **Account in one line:** what they do and where the relationship is.
- **What changed:** up to 3 signals, each with its date and source.
- **Open issues:** each burning issue with the customer's own words.
- **Who is in the room:** name, title, stance, last contact.
- **Warm intros:** people in the user's network at the account.
- **Open action items:** what the user owes and what they owe the user.
- **3 questions to ask:** based on the open issues and the new signals.
- Cite each fact with its `app_url`. End with the `app_url` of the account.

Read only.
