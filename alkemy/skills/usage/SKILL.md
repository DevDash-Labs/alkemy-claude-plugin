---
name: usage
description: Show the user's alkemy credit balance and what they spent. Use only when the user asks, for example "how many credits do I have left", "what did I spend this month", "/alkemy:usage".
user-invocable: true
---

# Usage

Use this skill only when the user asks about credits or spend. Never bring up credits on your own.

1. Call `get_credit_usage`.
2. Reply in three short lines:
   - Spendable now: `spendable` credits. If `budget_limited` is true, say that a monthly budget sets this number, and give `balance` as the workspace balance.
   - Spent today: `spent_today`. Spent this month: `spent_this_month`, of which `spent_this_month_through_mcp` through Claude and other agents, and `spent_this_month_in_app` in alkemy.
   - Billing page: `app_url`.
3. Round to whole credits. Do not add advice about saving credits.
