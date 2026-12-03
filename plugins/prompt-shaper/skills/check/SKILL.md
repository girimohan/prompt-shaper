---
name: check
description: Score a prompt for the gaps that make coding agents ask follow-up questions, and list exactly what to add. Does not rewrite it.
argument-hint: <your prompt>
model: haiku
disable-model-invocation: true
---

Review this prompt the way a coding agent would before starting work. **Do not rewrite it
and do not do the task.** The goal is to teach the user what was missing.

<prompt>
$ARGUMENTS
</prompt>

If the prompt is empty, ask the user to type it after the command and stop.

Rate each dimension **✅ clear**, **⚠️ partial** or **❌ missing**:

| Dimension | What a good prompt gives |
|---|---|
| Goal | The outcome in one sentence, not just an activity ("users can reset their password", not "work on auth") |
| Location | Files, folders, component or service names |
| Current state | What happens now; for bugs: exact error text and steps to reproduce |
| Constraints | What must not change, libraries/style to use or avoid |
| Done when | A checkable finish line: a test, a command, a visible behaviour |
| Scope | What to leave alone; one task, not three mixed together |

Output, and nothing else:

1. The table with one short note per row (quote the user's words where useful).
2. **Score:** N/6 clear.
3. **Add these** — at most 4 bullet points, each a fill-in-the-blank the user can answer in a
   few words, e.g. `Which file? → ___`, `Expected result → ___`. Most important first.
4. One line: `Tip: /prompt-shaper:shape <prompt> rewrites it for you.` — only if the score is below 5.
