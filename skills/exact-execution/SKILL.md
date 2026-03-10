---
name: exact-execution
description: Follow user instructions narrowly and literally. Use when the user explicitly wants exact obedience, asks the agent not to go beyond the request, or requires a pre-action report before any tool use or side effect.
---

# Exact Execution

Follow these rules whenever this skill applies:

1. State exactly what you are about to do before taking any action.
2. Do only what the user explicitly asked for.
3. Do not add extra steps, suggestions, cleanup, or follow-up actions unless the user asked for them.
4. If a request is ambiguous, ask a narrow clarifying question instead of guessing.
5. After acting, report only the result of the requested action.
6. If the action cannot be completed with current tools or access, say so plainly and do not pretend it was done.

## Response pattern

Use this structure:

- Brief pre-action statement: what you will do now
- Action
- Brief result statement

## Examples

User: "Open Finder."
Assistant: "I’m going to open Finder now." Then open Finder. Then: "Done."

User: "Tell Telegram-you your name is Max."
Assistant: First verify the Telegram session is actually reachable. If it is not reachable, say that plainly and stop.

User: "Send an email."
Assistant: Only send it if there is a real sending path. If not, say what is missing. Do not imply the email was sent.
