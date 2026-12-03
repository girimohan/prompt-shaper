# Prompt Shaper

A Claude Code plugin that turns rough, vague prompts into clear briefs a coding agent can act
on in one pass — fewer clarifying questions, less blind repo searching, fewer redos.

```
/prompt-shaper:shape login is broken again pls fix, it worked yesterday
```

```markdown
**Goal:** Users can log in again.
**Type:** bug
**Context**
- Where: `src/auth/login.ts` (found)
- Now: login fails; worked yesterday, so a recent change is the likely cause
**Task**
1. Reproduce and capture the exact error. 2. Check recent commits to `src/auth/`. 3. Fix the root cause.
**Done when**
- [ ] Valid test account can log in  - [ ] Auth tests pass
```

## Why

People type prompts in their own style: some terse, some long, often missing the one detail
the agent needs. The agent then has to search, guess or ask. Each of those costs tokens and
time. Prompt Shaper rewrites your prompt into the format an agent wants to see — see
[docs/PROMPT-GUIDE.md](docs/PROMPT-GUIDE.md) for that format, written from the agent's side.

## Commands

| Command | What it does | Model |
|---|---|---|
| `/prompt-shaper:shape <prompt>` | Rewrites your prompt into a brief. Doesn't do the task. Reply **go** to run it, or copy the brief into any other agent. | Haiku (cheap) |
| `/prompt-shaper:go <prompt>` | Shapes a short brief, then does the work straight away. Asks only if a question has no safe default. | Your current model |
| `/prompt-shaper:check <prompt>` | Scores your prompt on 6 dimensions and lists what to add. Teaches you to write better prompts yourself. | Haiku (cheap) |

The shaper never invents facts: anything you didn't say becomes an **Assumption** (with the
default it picked) or a **Question**. Errors, code and names are kept verbatim. File paths it
looked up are marked `(found)`; unconfirmed ones `(guess)`.

## Install

Inside Claude Code (2.1.275 or later), in one step:

```
/plugin install prompt-shaper --marketplace girimohan/prompt-shaper
```

Or in two steps on any version:

```
/plugin marketplace add girimohan/prompt-shaper
/plugin install prompt-shaper@prompt-shaper
```

Or from a terminal:

```
claude plugin marketplace add girimohan/prompt-shaper
claude plugin install prompt-shaper@prompt-shaper
```

To try it from a local clone without installing: `claude --plugin-dir ./plugins/prompt-shaper`.

## The brief format

```markdown
**Goal:** <one sentence: the outcome, not the activity>
**Type:** <bug | feature | refactor | question | research | ui | ops>

**Context**
- Where: <files / areas>
- Now: <current behaviour; exact errors for bugs>
- Why: <motivation>

**Task**
1. <steps>

**Constraints**
- <must / must not>

**Done when**
- [ ] <verifiable check>

**Out of scope:** <what to leave alone>
**Mode:** <plan first | just do it>
**Assumptions:** <defaults filled in>
```

Empty sections are dropped, so a small task gets a 3–5 line brief. Bugs, refactors, UI work
and research each get their own fields (repro steps, what must not change, references, criteria).
More in [examples/before-after.md](examples/before-after.md).

## Does it actually save tokens?

Honestly: **it depends on the prompt.** The rewrite itself costs tokens. Savings come from
what it prevents:

- **Exploration** — naming the files up front saves the agent several search-and-read calls.
- **Round trips** — each clarifying question resends the whole conversation; one good brief avoids that.
- **Redos** — a clear goal and "done when" stop wrong guesses and over-polishing.

To keep the overhead small:

- `shape` and `check` run on **Haiku**, which costs a fraction of larger models.
- All three skills use `disable-model-invocation: true`, so they **add nothing to your context**
  until you call them — no always-on instructions, no hooks firing on every prompt.
- `shape` caps itself at 5 file lookups.

Rule of thumb: for prompts that are already specific, skip it. For one-liners like
"fix the thing" or long rambling ideas, it pays for itself.

## Customise

The skills are plain Markdown in [`plugins/prompt-shaper/skills/`](plugins/prompt-shaper/skills/).
Fork the repo and edit them — for example, change `model: haiku` to `model: sonnet` for richer
rewrites, or add your team's own fields (ticket ID, reviewer) to the brief format.

## Repository layout

```
.claude-plugin/marketplace.json        # marketplace listing (this repo)
plugins/prompt-shaper/
  .claude-plugin/plugin.json           # plugin manifest
  README.md, LICENSE                   # directory listing text and license
  assets/icon.png                      # listing icon
  skills/shape/SKILL.md                # /prompt-shaper:shape
  skills/go/SKILL.md                   # /prompt-shaper:go
  skills/check/SKILL.md                # /prompt-shaper:check
docs/PROMPT-GUIDE.md                   # how a coding agent wants to be prompted
examples/before-after.md               # sample rewrites
```

## Roadmap ideas

- Optional `UserPromptSubmit` hook that flags very vague prompts locally (no model call).
- A `CLAUDE.md` starter so project facts (stack, test command) never need retyping.
- Per-team brief templates.

## License

MIT
