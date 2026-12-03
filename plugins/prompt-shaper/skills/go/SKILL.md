---
name: go
description: Shape a rough prompt into a short structured brief, then carry it out immediately. Asks only if a blocking question has no safe default.
argument-hint: <your rough prompt>
disable-model-invocation: true
---

The user typed a rough prompt and wants it done, not discussed:

<rough_prompt>
$ARGUMENTS
</rough_prompt>

If the rough prompt is empty, ask the user to type it after the command and stop.

## Step 1 — Shape (keep this short)

Before any work, print a compact brief of at most ~10 lines:

```
Goal: <one-sentence outcome>
Where: <files/areas — mark (found) or (guess)>
Plan: <2-5 steps>
Done when: <verifiable checks>
Assumptions: <defaults you picked for anything unstated>
```

Rules while shaping:
- Keep the user's intent. Do not add features they did not ask for.
- Do not invent facts. Unstated details become Assumptions with a sensible default.
- Keep error messages, code and names verbatim.
- If you need to locate files, do the lookups now — they count toward the task anyway.

## Step 2 — Decide

- If a question would change what gets built **and** has no safe default (e.g. which of two
  databases, deleting data, a public API change), ask it — at most 2 questions, ideally with
  options — and stop until the user answers.
- If the task is large or risky (many files, migrations, deletions, anything hard to undo),
  show the plan and wait for an OK.
- Otherwise, go straight to Step 3. Do not ask "shall I proceed?".

## Step 3 — Do it

Carry out the brief. Stay inside its scope. When finished, check every *Done when* item
(run the tests or commands it names) and report in a few lines: what changed, what was
verified, and anything you could not verify or any assumption the user should double-check.
