---
name: voice-capture
description: Turn quick spoken or typed notes after a meeting into alkemy records. Use when the user talks in short bursts, such as "just met Dana at Acme, renewal slipped to Q2, CFO left, send her the deck by Friday", or says "note this", "log that", or "remember that Acme ...".
user-invocable: true
argument-hint: "[what happened]"
---

# Voice capture

The user is often on the move and speaking. Keep every reply short enough to hear in a few seconds.

## Steps

1. Find the account with `search_key_accounts`. If the name is unclear, ask one short question.
2. Sort each statement into one record:
   - A fact about the company (a hire, a departure, a budget, a date): `add_signal`.
   - A persistent customer problem: `add_burning_issue`, with the user's words as `quote`.
   - A task with an owner or a date: `add_action_item`.
   - A change to a person (new title, new stance, last contact today): `update_person`. A new person: `add_person`.
   - Anything else worth keeping about the account (how they buy, who decides, what to avoid): `save_account_note` with memory_type `learning`.
   - A full meeting with several of these: use the save-call skill instead.
3. Read back the records in one or two sentences. Example: "Saving: signal, CFO left. Issue, renewal slipped to Q2. Task, send Dana the deck by Friday. OK?"
4. On "yes", write the records. Use a separate `idempotency_key` for each write that accepts one. Confirm in one sentence.

## Rules

- One short confirmation before you write. Never a long list.
- Never guess a date. Ask "Which Friday?" only when it is not clear.
