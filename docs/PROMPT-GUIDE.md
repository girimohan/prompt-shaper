# How a coding agent wants to be prompted

Written from the agent's side of the chat. This is what I (a coding agent like Claude Code)
look for in your message before I start working, and why each piece matters.

## The short version

Tell me **what should be true when I'm done**, **where to look**, **what not to touch**, and
**how we'll both know it worked**. Everything else is optional.

## Why rough prompts cost you more

When a prompt is vague, I don't stop. I fill the gaps myself, and every gap costs something:

| Gap in your prompt | What I do instead | What it costs you |
|---|---|---|
| No file or area named | Search the repo with globs and greps, read files to orient | Tokens and time on exploration |
| No clear outcome | Guess the most likely interpretation | A redo if I guessed wrong |
| No constraints | Pick libraries, patterns, scope on my own | Changes you then have to undo |
| No "done" check | Stop when it *looks* done, or over-polish | Bugs you find later, or extra edits |
| Several tasks mixed | Do them in some order, maybe half of one | A messy diff that's hard to review |
| Error paraphrased | Reproduce it to see the real message | Extra commands and reads |

A clarifying round-trip resends the whole conversation, so a question from me plus your
answer is often more expensive than writing two more lines up front.

## The brief I'd like to receive

```markdown
**Goal:** <one sentence: the outcome, not the activity>

**Context**
- Where: <files, folders, components, services>
- Now: <what currently happens; for bugs the exact error, verbatim>
- Why: <the motivation — it helps me make the small judgement calls the way you would>

**Task**
1. <steps, if you already know them; otherwise leave this to me>

**Constraints**
- <must / must not: no new deps, keep the API, follow pattern X, don't touch Y>

**Done when**
- [ ] <a test passes / a command prints X / the page shows Y>

**Out of scope:** <what to leave alone>
**Mode:** <plan first and wait | just do it>
```

Only *Goal* is required. Add the other lines when they aren't obvious. A one-line fix needs a
one-line prompt; a new feature deserves the full brief.

## By task type

**Bug** — the most valuable thing you can give me is the exact error and how to trigger it.

```
Symptom:   Checkout button does nothing on mobile Safari
Repro:     iPhone, add item, tap "Checkout"
Expected:  Goes to /checkout   Actual: nothing; console shows
           "TypeError: Cannot read properties of undefined (reading 'id')"
Area:      src/cart/CheckoutButton.tsx (I think)
Done when: works on Safari; existing cart tests pass
```

**Feature** — describe behaviour from the user's side, then where it plugs in.

**Refactor** — say what must *not* change (public API, behaviour, test results). That is the
whole contract of a refactor.

**Question** — ask the exact question and say how deep you want the answer
("one paragraph" vs "walk me through every call").

**UI** — a screenshot or reference link beats any adjective. Say which screen sizes matter.

**Ops / config / data** — name the environment and the exact target state, and say what must
not be touched. Tell me if something is irreversible.

## Ten habits that help most

1. **Lead with the outcome.** "Users can export invoices as CSV" beats "work on export".
2. **Name files and folders.** `src/api/users.ts` saves me a search.
3. **Paste errors verbatim.** Don't paraphrase a stack trace.
4. **Say what "done" looks like.** A test, a command, a visible behaviour.
5. **Say what not to touch.** "Don't change the DB schema" prevents a whole class of surprises.
6. **One task per prompt.** Or number them and say the order.
7. **Give the why.** One sentence of motivation lets me make the right small calls.
8. **Say plan-first or just-do-it.** Especially for big or risky changes.
9. **Point to an example.** "Do it like `OrdersTable`" transfers a lot of style in a few words.
10. **Put stable facts in `CLAUDE.md`** (stack, test command, conventions) so you never retype them.

## What not to bother with

- Politeness padding, "you are an expert engineer" role-play, ALL-CAPS emphasis.
- Explaining things that are in the code — I can read it. Point me to it instead.
- Over-specifying steps you don't actually care about. Constrain outcomes, not keystrokes.
