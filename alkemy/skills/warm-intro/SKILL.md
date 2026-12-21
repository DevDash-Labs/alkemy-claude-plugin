---
name: warm-intro
description: Find who the user knows at a company or near a person, and draft an intro request or a LinkedIn note. Use when the user says "who do I know at Acme", "can anyone introduce me to Dana", "find me a warm path into Acme", or "do I know anyone there".
user-invocable: true
argument-hint: "[company or person]"
---

# Warm intro

## Steps

1. If the user named a person, call `find_connection` with `name` and `company`. If the user named a company, call `search_network` with `company`, and again with `worked_at` set to the company to find people who worked there before.
2. If the account is a Key Account, call `get_connection_paths` for it. It gives ranked intro paths through the firm's people, best first. Use `mode` `network` for the user's own direct connections there. If `computing` is true, the paths are being updated: read them again in a minute. Call `run_connection_paths` only when the user asks to refresh them. Both use no credits.
3. Also call `list_people` for the stakeholders, and `get_brief` for context.
4. Rank the paths, and keep the order `get_connection_paths` gives:
   - A current employee in the user's network first.
   - Then a former employee.
   - Then a shared school or a shared past employer with a stakeholder.
5. Show at most 5 paths. For each one, say who, how they connect, and why that path is strong or weak.
6. When the user picks a path, draft the message:
   - To ask a connection for an intro, or to write to a stakeholder directly.
   - Keep a connection request note under 200 characters.
   - To send it by email instead, get the address with `find_email` (it uses credits for each email found), then follow the outreach skill.
7. If the user wants to send it on LinkedIn:
   - Call `get_linkedin_status` first. If LinkedIn is not connected, call `get_connect_link` with channel `linkedin` and give the user the link.
   - Call `prepare_linkedin_send` with `action` `message` for a 1st-degree connection, `request` for a connection request, or `inmail` for someone outside the network. Put the exact text in each recipient's `text`.
   - Then follow the outreach skill: show the full text, and send with the `plan_id` only after the user approves it.

## Rules

- Never send without the approval form.
- Say when a path rests on old data, such as a job that ended years ago.
- When the user says who they know, or who knows whom, save it with `record_relationship_claim` (`knows`, `third_party` or `intro_willingness`). Knowing someone is not an offer to introduce them: save an offer only when the user says it. `list_relationship_claims` and `retract_relationship_claim` read and withdraw the user's own claims.
- Reading the network uses no credits. If the user asks to refresh profiles, `enrich_connections` uses credits. Say so first.
