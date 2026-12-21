---
name: park
description: (Claude desktop app only) Park this session so it shows as "Waiting <title>" under the new-chat box in the Claude desktop app, as a reminder to come back. Optional argument is the label to show.
disable-model-invocation: true
---

# Park

Make this session show as **Waiting** on the desktop app's new-chat screen by leaving one question open for the user. The app marks a session "Waiting" (state `needs_input`) while a question waits for an answer, and lists it under the composer with the session's title.

## Check first

This skill needs two Claude desktop app tools: `AskUserQuestion` and `mcp__ccd_session_mgmt__set_session_title` (it may be deferred: look for it with ToolSearch). If either is missing — for example in Codex or a terminal CLI — reply with exactly this and stop:

> `/park` only works in the Claude desktop app (Code tab). Nothing was changed.

Do not attempt the steps below with substitute tools.

## Steps

1. **Pick the label.** Use the argument if one was given. Otherwise write a 2–5 word label for what this session is about (e.g. `Project template`).
2. **Set the title to the label.** Call `mcp__ccd_session_mgmt__set_session_title` with `session_id: "self"` and the label (load it with ToolSearch first if it is deferred). Don't add "Waiting" or emoji to the title: the app adds "Waiting" itself. If the rename is declined, keep going with the current title.
3. **Leave a resume note** in your reply, at most three lines: where things stand and the next step on return. Nothing else.
4. **Open the question, as your last action.** Call `AskUserQuestion` with one question:
   - question: `<label>: ready to resume?`
   - header: `Resume`
   - options: `Resume now` (description: the next step from the resume note) and `Keep waiting` (description: "Re-open this question so the Waiting marker stays.")

## When the question comes back

- **Resume now** → carry on from the resume note.
- **Keep waiting** → call `AskUserQuestion` again with the same question, and say nothing else.
- **The user sent a message instead** → the session is unparked; answer that message. Don't re-ask.

## Limits

Desktop app only. The marker lasts only while the question stays open; answering it or sending any message clears it.
