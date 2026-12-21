---
name: save-call
description: Save a call or meeting transcript to an alkemy account. Use when the user asks to save, log or file a call, a meeting or a transcript.
---

1. Read the transcript yourself. Pull out the attendees, burning issues, signals and action items.
2. Each burning issue needs an exact quote from the transcript. Check every quote against the text before you send it.
3. Call `save_call` once with everything. Pass an `idempotency_key`, so a retry never saves twice. Use `create_account_if_missing` when the company may be new.
4. If the result says `needs_confirmation`, show the preview and ask the user before you call `create_key_account`.
5. Tell the user what was saved and give the `app_url`.

If the user gives a transcript file (.txt, .md, .vtt, .srt, .docx or .pdf), send it as `transcript_file_base64` with `transcript_file_name` instead of `transcript`.

To replace a saved transcript, call `delete_call` (it asks first), then save the call again.

If the result says `rate_limited`, wait `retry_after_seconds`, then try again.
